# Build & Asset Processing

All build commands run inside the KTD container.

## Development Builds

```bash
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn build'          # Full build (CSS + JS + API docs)
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn css:build'       # CSS compilation for both interfaces
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn js:build'        # JavaScript bundling
```

## Production Builds

```bash
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn build:prod'      # Optimized production build
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn css:build:prod'  # Production CSS with minification
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn js:build:prod'   # Production JS with optimization
```

## Watch Mode

```bash
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn css:watch'       # Watch CSS files
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn js:watch'        # Watch JS files
```

## Swagger/OpenAPI Development

**IMPORTANT**: After editing `.yaml` files in `api/v1/swagger/`, you must rebuild and restart:

```bash
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'yarn build'
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'restart_all'

# Then run API tests
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'prove t/db_dependent/api/v1/yourtest.t'
```

Changes to swagger YAML are not reflected until `yarn build` + `restart_all` — the build compiles the OpenAPI spec and services must reload it.

## Formatting / tidying

**Always format with `misc/devel/tidy.pl`, never by running prettier directly.**
It handles Perl (perltidy), JS/Vue/TS and Template Toolkit files:

```bash
ktd --name "${KTD_INSTANCE:-kohadev}" --shell --run 'perl misc/devel/tidy.pl path/to/file'
```

Do not use `npx prettier --write`, `yarn prettier --write` or editor
format-on-save on `.tt` / `.inc` files. The Koha TT prettier plugin rewrites
`</head>`, `<body ...>` and `</body>` as HTML comments (`<!--</head>-->`) and
only `tidy.pl` reverts that (it also normalises newlines around `<script>`
tags). Run raw, it leaves the page head and body commented out.

The damage is not self-healing: running `tidy.pl` on an already-damaged file
leaves it damaged, and `xt/tt_tidy.t` passes on it, so CI will not catch it.
After tidying a template, check:

```bash
git diff | grep '^+.*<!--\(</head>\|<body\|</body>\)'   # must print nothing
```

If a file is already damaged, revert the three tags by hand
(`<!--</head>-->` → `</head>`, `<!--<body ...>-->` → `<body ...>`,
`<!--</body>-->` → `</body>`) and confirm
`tidy.pl --silent --no-write <file> | diff - <file>` is empty.

## JS/CSS Linting

```bash
npx eslint .               # JavaScript/TypeScript/Vue linting
npx stylelint "**/*.scss"  # CSS/SCSS linting
```

Prettier is configured in `.prettierrc.js`: 4-space indent, `trailingComma: "es5"`,
`arrowParens: "avoid"`. Template Toolkit files (`*.tt`, `*.inc`) use the
`@koha-community/prettier-plugin-template-toolkit` parser with `printWidth: 240`
and `htmlWhitespaceSensitivity: "strict"`. That configuration is applied by
`tidy.pl`; do not invoke prettier yourself to apply it.
