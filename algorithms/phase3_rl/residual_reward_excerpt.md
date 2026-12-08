# Bounded residual and reward excerpts

Source snapshot: `review_bundle_llc_final_full_cuda_20261119_s49/source/Phase3/phase03_rl_train.py` (SHA-256 `4ed1086d7e1449b32ba3fbd40cea81e5105f3a294cd6663509e88718c804da5f`).

The excerpts show the reward computation (lines 298-375) and bounded frequency-residual map with applied-action feedback (lines 1157-1175 and 1247-1267). The three training manifests record `w_action_rate = 1.0`. These are excerpts from the project implementation, not standalone scripts.

## Reward computation

```python
def compute_reward(
    cfg: "RewardConfig",
    p: "Params",
    *,
    error_v: float,
    ref_v: float,
    v_peak: float,
    v_min: float,
    i_rms: float,
    i_peak: float,
    fs: float,
    last_fs: float,
    shielded: bool,
    failure: str,
    action_change: float = 0.0,
) -> tuple[float, dict[str, float]]:
    """
    Compute one step's reward as a documented, dimensionless, weighted
    sum of named, physically-relevant components (RewardConfig's
    docstring documents the normalization convention and what is
    deliberately excluded). Returns (total_reward, components) where
    components holds BOTH the raw (unweighted, dimensionless) and the
    weighted value of every term, for per-step logging -- nothing here
    enforces a hard constraint; see LLCEnv._limits() for that.
    """
    overshoot_tol = (
        cfg.overshoot_tolerance_v
        if cfg.overshoot_tolerance_v is not None
        else p.Vdelta
    )
    irms_limit = cfg.irms_limit_a if cfg.irms_limit_a is not None else p.Imax
    ipeak_limit = cfg.ipeak_limit_a if cfg.ipeak_limit_a is not None else p.Imax
    ripple_tol = cfg.ripple_tolerance_frac_of_vref * p.Vref
    slew_budget = p.slew_Hz_per_s * p.Ts

    raw: dict[str, float] = {
        "voltage_error": -(error_v / cfg.voltage_tolerance_v) ** 2,
        "overshoot": -(
            (max(0.0, v_peak - ref_v) / overshoot_tol) ** 2
            if overshoot_tol > 0.0 else 0.0
        ),
        "ripple": -(
            (max(0.0, v_peak - v_min) / ripple_tol) ** 2
            if ripple_tol > 0.0 else 0.0
        ),
        "i_rms": -(
            (i_rms / irms_limit) ** 2 if irms_limit > 0.0 else 0.0
        ),
        "i_peak": -(
            (i_peak / ipeak_limit) ** 2 if ipeak_limit > 0.0 else 0.0
        ),
        "freq_slew": -(
            (abs(fs - last_fs) / slew_budget) ** 2
            if slew_budget > 0.0 else 0.0
        ),
        "shield": -1.0 if shielded else 0.0,
        "terminal_failure": -1.0 if failure else 0.0,
        "action_rate": -(float(action_change) ** 2),
    }
    weight = {
        "voltage_error": cfg.w_voltage_error,
        "overshoot": cfg.w_overshoot,
        "ripple": cfg.w_ripple,
        "i_rms": cfg.w_irms,
        "i_peak": cfg.w_ipeak,
        "freq_slew": cfg.w_freq_slew,
        "shield": cfg.w_shield,
        "terminal_failure": cfg.w_terminal_failure,
        "action_rate": cfg.w_action_rate,
    }
    components: dict[str, float] = {}
    total = 0.0
    for key, value in raw.items():
        weighted = value * weight[key]
        components[f"reward_{key}_raw"] = float(value)
        components[f"reward_{key}_weighted"] = float(weighted)
        total += weighted
    return float(total), components
```

## Residual frequency interval

```python
        slew_step = p.slew_Hz_per_s * p.Ts

        # Keep baseline close enough that a bounded residual can intersect
        # the actuator's slew-feasible frequency interval.
        baseline = float(np.clip(
            baseline,
            self.last_fs - slew_step - p.Deltaf,
            self.last_fs + slew_step + p.Deltaf,
        ))
        baseline = float(np.clip(baseline, p.fmin, p.fmax))

        lo = max(p.fmin, self.last_fs - slew_step, baseline - p.Deltaf)
        hi = min(p.fmax, self.last_fs + slew_step, baseline + p.Deltaf)
        if lo > hi + 1e-8:
            raise ModelError("empty_actuator_frequency_interval")

        requested = baseline + p.Deltaf * action
        fs = float(np.clip(requested, lo, hi))
        slew_limited = abs(fs - requested) > 1e-8
```

## Applied-action feedback

```python
        applied_action = float(
            np.clip((fs - baseline) / p.Deltaf, -1.0, 1.0)
        )
        failure = self._limits(result)
        self.failure = failure

        error = ref_used - result["v"]
        reward, reward_components = compute_reward(
            self.reward_cfg, p,
            error_v=error,
            ref_v=ref_used,
            v_peak=result["v_peak"],
            v_min=result["v_min"],
            i_rms=result["i_rms"],
            i_peak=result["i_peak"],
            fs=fs,
            last_fs=prev_fs,
            shielded=shielded,
            failure=failure,
            action_change=applied_action - self.prev_action,
        )
```
