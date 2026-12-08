# MLESO-STSMC comparator excerpt

Source snapshot: `review_bundle_llc_final_full_cuda_20261119_s49/source/Phase4/phase04_robustness.py` (SHA-256 `a196ab2f4ab996ba965ade4f728127860d266bf5064c5c9ebd4c2f2dc3139d39`), methods at lines 1172-1242 of class `MLESOSTSMC` (identified comparator `qs_eso_stsmc_p4_v1`).

The excerpt preserves the comparator implementation used by the independent evaluation phase. It depends on project configuration, NumPy, `math`, and the source-project EpisodeFailure exception.

```python
    def __init__(self, cfg: dict, calibration: dict):
        tuning = cfg["controllers"]
        actuator = cfg["actuator"]
        self.cfg = cfg
        self.fn = float(actuator["fs_nom_hz"])
        self.fmax = float(actuator["fs_max_hz"])
        self.Kn = float(tuning["qs_kn_v_per_hz"])
        self.L = float(tuning["qs_eso_gain"])
        self.k1 = float(tuning["qs_k1_sqrt_v"])
        self.k2 = float(tuning["qs_k2_v_per_s"])
        self.w_max = float(tuning["qs_w_max_v"])
        self.f_floor = max(float(actuator["fs_min_hz"]),
                           float(tuning["qs_f_floor_hz"]))
        if not (self.Kn < 0.0 and 0.0 < self.L < 1.0
                and self.k1 >= 0.0 and self.k2 >= 0.0
                and self.w_max >= 0.0 and self.f_floor < self.fmax
                and all(math.isfinite(x) for x in (
                    self.Kn, self.L, self.k1, self.k2, self.w_max))):
            raise EpisodeFailure("COMPARATOR_PARAMETERS_INVALID")
        self.reset()

    def reset(self) -> None:
        self.d: float | None = None
        self.w = 0.0
        self.pending_w: float | None = None
        self.last_command: float | None = None
        self.steps = 0
        self.unrealised_steps = 0
        self.floor_clip_steps = 0
        self.fmax_clip_steps = 0
        self.last_bound = "NONE"

    def command(self, observation: dict, dt: float) -> float:
        v = float(observation["v_out_v"])
        ref = float(observation["reference_v"])
        applied_prev = float(observation["fs_hz"])
        if not all(math.isfinite(x) for x in (v, ref, applied_prev, dt)):
            raise EpisodeFailure("NONFINITE_OBSERVATION")
        u_prev = applied_prev - self.fn
        if self.d is None:
            self.d = v - self.Kn * u_prev
        self.d += self.L * (v - self.d - self.Kn * u_prev)

        if self.pending_w is not None:
            if abs(self.last_command - applied_prev) <= 1e-6:
                self.w = self.pending_w
            else:
                self.unrealised_steps += 1
        s = v - ref
        direction = float(np.sign(s))
        u = -self.k1 * math.sqrt(abs(s)) * direction + self.w
        raw = self.fn + (ref + u - self.d) / self.Kn
        if not math.isfinite(raw) or not math.isfinite(self.d):
            raise EpisodeFailure("OBSERVER_DIVERGENCE")
        command = float(np.clip(raw, self.f_floor, self.fmax))
        self.last_bound = (
            "BRANCH_FLOOR" if raw < self.f_floor
            else "FS_MAX" if raw > self.fmax else "NONE"
        )
        self.floor_clip_steps += int(self.last_bound == "BRANCH_FLOOR")
        self.fmax_clip_steps += int(self.last_bound == "FS_MAX")
        if self.last_bound == "NONE":
            self.pending_w = float(np.clip(
                self.w - self.k2 * dt * direction, -self.w_max, self.w_max
            ))
        else:
            self.pending_w = None  # freeze w while the law saturates
        self.last_command = command
        self.steps += 1
        return command

```
