# Usage Guide (DRAFT)

> **[!] UNDER CONSTRUCTION / NOT FINAL**

### Basic Usage
Wrap your AUR helper or manual build command with `dcc-shield`:

```bash
dcc-shield makepkg -si
```

### Integration with AUR Helpers
Example with `paru`:

```bash
paru -S <package> --fm dcc-shield
```

### Verification
Run the included test suite to verify the isolation layers on your specific kernel:

```bash
./test-sandbox.sh
```
