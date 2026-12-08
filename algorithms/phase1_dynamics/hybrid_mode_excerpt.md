# Hybrid LLC plant excerpt

Source snapshot: `review_bundle_llc_final_full_cuda_20261119_s49/source/Phase4/phase04_robustness.py` (SHA-256 `a196ab2f4ab996ba965ade4f728127860d266bf5064c5c9ebd4c2f2dc3139d39`), methods at lines 715-778.

The excerpt shows the hybrid RECT/OFF state derivatives, RK4 step, and transition handling. It is a selected class-method excerpt and depends on definitions in the source project.

```python
    def rhs(self, t: float, state: np.ndarray, mode: str, q: int,
            bridge_sign: int) -> np.ndarray:
        p = self.params
        i_lm, i_lr, v_cr, _ = state
        v_out, i_rect, i_load = output_voltage(
            state, mode, q, t, self
        )
        vab = bridge_sign * self.vin(t) / 2.0

        if mode == "RECT":
            reflected = self.n * (v_out + p["Vd"])
            return np.array([
                (q * reflected - p["rLm"] * i_lm) / p["Lm"],
                (vab - v_cr - q * reflected
                 - p["rLr"] * i_lr) / p["Lr"],
                i_lr / p["Cr"],
                (i_rect - i_load) / p["Co"],
            ], dtype=float)

        common = float(i_lr)
        di = (
            vab - v_cr - (p["rLr"] + p["rLm"]) * common
        ) / (p["Lr"] + p["Lm"])
        return np.array([
            di, di, common / p["Cr"], -i_load / p["Co"]
        ], dtype=float)

    def rk4(self, t: float, state: np.ndarray, dt: float,
            mode: str, q: int, bridge_sign: int) -> np.ndarray:
        f = self.rhs
        k1 = f(t, state, mode, q, bridge_sign)
        k2 = f(t + dt / 2, state + dt * k1 / 2,
               mode, q, bridge_sign)
        k3 = f(t + dt / 2, state + dt * k2 / 2,
               mode, q, bridge_sign)
        k4 = f(t + dt, state + dt * k3,
               mode, q, bridge_sign)
        return state + dt * (k1 + 2*k2 + 2*k3 + k4) / 6

    def _event_value(self, t: float, state: np.ndarray,
                     mode: str, q: int, sign: int) -> float:
        if mode == "OFF":
            return abs(self.clamp_request(t, state, sign)) - 1.0
        return float(q * (state[1] - state[0]))

    def _enter_off(self) -> None:
        p = self.params
        i_lm, i_lr = float(self.x[0]), float(self.x[1])
        common = (
            p["Lm"] * i_lm + p["Lr"] * i_lr
        ) / (p["Lm"] + p["Lr"])
        self.projection_error_a = max(
            self.projection_error_a,
            abs(i_lm - common),
            abs(i_lr - common),
        )
        self.x[0] = self.x[1] = common
        self.mode = "OFF"
        self.mode_events += 1

    def _enter_rect(self, request: float) -> None:
        self.q = 1 if request > 0 else -1
        self.mode = "RECT"
        self.mode_events += 1
```
