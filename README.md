# Nuclei Templates

A collection of custom Nuclei templates for authorized security assessments.

Only run these templates against systems you own or have explicit permission to test.

## Validate

```bash
nuclei -validate -t .
```

## Run

```bash
nuclei -u https://target.example -t .
```