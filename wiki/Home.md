# SigmaOS-theme-switcher

SigmaOS integration component for **Theme switcher**.

## Commands

```bash
sigmaos-theme-switcher install   # install package + deploy defaults
sigmaos-theme-switcher deploy    # copy config templates to $HOME
sigmaos-theme-switcher status    # binary/package/config report
sigmaos-theme-switcher reset     # remove deployed config
sigmaos-theme-switcher open      # launch the application
```

## Design

- Shell-based component manager (Omarchy-style per-app repos)
- Secure defaults; no secrets stored
- Deterministic `test.sh` with isolated `$HOME`
