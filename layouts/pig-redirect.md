{{- $url := partial "pig-manual-url.html" . -}}
{{ if eq .Site.Language.Lang "en" -}}
[PIG manual in Markdown]({{ $url }}index.md)
{{ else -}}
[PIG 手册的 Markdown 版本]({{ $url }}index.md)
{{ end -}}
