# gitIgnoreOwn

Intentional local workspace for private runtime artifacts (`backups/`, `certs/`, `env/`, `jwt/`, `keys/`, `kube/`, `logs/`, `runtime/`, `secrets/`).

- Only this `README.md` and the empty `.gitkeep` directory markers are tracked in Git (see [`.gitignore`](../.gitignore)).
- All files created inside these subdirectories are strictly git-ignored so local secrets, keys, dumps, and logs cannot be committed accidentally.
- Full local environment and secret-handling instructions: [General_Instruction_EN.md](../docs/General_Instruction_EN.md) (English) | [General_Instruction.md](../docs/General_Instruction.md) (Polish).
