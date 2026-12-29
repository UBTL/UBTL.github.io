# Markdown Cheat Sheet

Quick examples of formatting you can use on any page.

## Headings & Text

```markdown
## Section Heading
### Subsection Heading

**Bold text**, *italic text*, `inline code`, and [a link](https://github.com/UBTL).
```

## Lists

- Bullet item one
- Bullet item two
    - Nested item

1. Numbered item one
2. Numbered item two

## Code Blocks

````markdown
```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```
````

Renders as:

```python
def greet(name: str) -> str:
    return f"Hello, {name}!"
```

## Callout Boxes (Admonitions)

!!! note "Note Title"
    Use `!!! note`, `!!! tip`, `!!! warning`, or `!!! danger` to highlight important info.

??? info "Collapsible Box"
    Use `???` instead of `!!!` to make a box that starts collapsed.

## Tables

| Column A | Column B | Notes |
| --- | --- | --- |
| Item 1 | Value 1 | Works out of the box |
| Item 2 | Value 2 | Easy to read in plain text |
