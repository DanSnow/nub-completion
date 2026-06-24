## generate

> generate completion

```bash
set -euo pipefail

SPEC="$(dirname "$0")/nub.usage.kdl"
OUT="$(dirname "$0")/completion"

usage lint "$SPEC"

mkdir -p "$OUT"

usage generate completion zsh  nub -f "$SPEC" > "$OUT/_nub"
usage generate completion bash nub -f "$SPEC" > "$OUT/nub.bash"
usage generate completion fish nub -f "$SPEC" > "$OUT/nub.fish"
```
