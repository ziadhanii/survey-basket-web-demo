# Taiga UI icons

Taiga UI resolves an icon such as `@tui.x` to `assets/taiga-ui/icons/x.svg`
(its default assets path), so the icons a component asks for have to exist
here or the control draws an empty box.

Source: the `@taiga-ui/icons` package, version 5.37.0, `src/*.svg`
(https://github.com/taiga-family/taiga-ui, Apache-2.0; the set is derived from
Lucide, ISC). Copied into the repo rather than fetched at runtime, and only
the icons the app actually uses are kept.
