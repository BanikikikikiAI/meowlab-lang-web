# MeowLab Web Translations (`meowlab-lang-web`)

[![Main Site](https://img.shields.io/badge/Website-meowlab.fun-f59e0b?style=for-the-badge)](https://meowlab.fun)
[![Main Repo](https://img.shields.io/badge/Main_Repo-BANSAFAn%2Fmeowproject-181717?style=for-the-badge&logo=github)](https://github.com/BANSAFAn/meowproject)
[![Languages](https://img.shields.io/badge/Languages-15-22c55e?style=for-the-badge)](#supported-languages)

Dedicated localization repository and Git submodule for **[MeowLab](https://meowlab.fun)** (`BANSAFAn/meowproject`).

Keeping translations in a separate repository allows faster updates, cleaner Pull Requests from translators, and lightweight loading for the web catalog.

## Folder Structure

```text
meowlab-lang-web/
├── ui/                 # Full website UI strings (15 languages, 505+ keys each)
│   ├── uk.json
│   ├── en.json
│   ├── de.json
│   └── ...
├── projects/           # Translated project taglines, descriptions, and features (272+ projects × 15 languages)
│   ├── uk.json
│   ├── en.json
│   ├── de.json
│   └── ...
└── readme/             # Localized README files for the main MeowLab repository
    ├── README.uk.md
    ├── README.de.md
    └── ...
```

## Supported Languages

| Code | Language | UI | Projects | README |
| :--- | :--- | :---: | :---: | :---: |
| `uk` | Українська | ✅ | ✅ | [README.uk.md](./readme/README.uk.md) |
| `en` | English | ✅ | ✅ | [Main README](https://github.com/BANSAFAn/meowproject/blob/main/README.md) |
| `de` | Deutsch | ✅ | ✅ | [README.de.md](./readme/README.de.md) |
| `pl` | Polski | ✅ | ✅ | [README.pl.md](./readme/README.pl.md) |
| `be` | Беларуская | ✅ | ✅ | [README.be.md](./readme/README.be.md) |
| `kk` | Қазақша | ✅ | ✅ | [README.kk.md](./readme/README.kk.md) |
| `cs` | Čeština | ✅ | ✅ | [README.cs.md](./readme/README.cs.md) |
| `ro` | Română | ✅ | ✅ | [README.ro.md](./readme/README.ro.md) |
| `mo` | Moldovenească | ✅ | ✅ | [README.mo.md](./readme/README.mo.md) |
| `hu` | Magyar | ✅ | ✅ | [README.hu.md](./readme/README.hu.md) |
| `fr` | Français | ✅ | ✅ | [README.fr.md](./readme/README.fr.md) |
| `es` | Español | ✅ | ✅ | [README.es.md](./readme/README.es.md) |
| `tr` | Türkçe | ✅ | ✅ | [README.tr.md](./readme/README.tr.md) |
| `zh` | 简体中文 | ✅ | ✅ | [README.zh.md](./readme/README.zh.md) |
| `ja` | 日本語 | ✅ | ✅ | [README.ja.md](./readme/README.ja.md) |

## Contributing

1. Fork this repository.
2. Edit files in `ui/<lang>.json`, `projects/<lang>.json`, or `readme/README.<lang>.md`.
3. Ensure valid JSON formatting and preserve placeholders such as `{count}` or HTML tags (`<strong>`, `<code>`).
4. Open a Pull Request — once merged, the main MeowLab site picks up the updated submodule automatically.
