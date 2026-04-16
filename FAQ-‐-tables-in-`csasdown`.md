## General

### Why don’t my old `kable()` tables work the same in `csasdown`?

The package has moved from a TeX/PDF workflow to a Word-based workflow.  
- `kable()` + `kableExtra` were designed primarily for LaTeX  
- Word output does not support many of those features  

For Word documents, `flextable` is now the recommended approach.

### What should I use instead of `kable()`?

Use `flextable`. It is designed for Word output and is fully supported in `csasdown`.

### Do I have to switch to `flextable`?

Not strictly—but in practice, yes for most cases.  
`kable()` has limitations in Word (e.g., column widths, styling), and `kableExtra` does not work with Word output.

## Basic Usage

### What is the simplest way to create a table?

    data.frame(a = 1:3, b = c("x", "y", "z")) |>
      flextable::flextable() |>
      flextable::autofit()

### What’s the recommended workflow for building tables?

Prepare your data *before* creating the table:

    data.frame(a = 1:3, b = 1:3) |>
      dplyr::mutate(c = a + b) |>
      dplyr::rename(total = c) |>
      flextable::flextable()

Avoid doing complex transformations inside `flextable`.

## Formatting

### How do I format a column as percentages?

Use `flextable`’s built-in formatting:

    data.frame(percent = c(100, 25, 72)) |>
      flextable::flextable() |>
      flextable::colformat_double(
        j = "percent",
        digits = 0,
        suffix = "%"
      )

### How should I handle missing values?

You can handle missing values directly within `flextable` using the `na_str` argument:

    data.frame(value = c(1.2, NA, 3.4)) |>
      flextable::flextable() |>
      flextable::colformat_double(
        j = "value",
        na_str = "-"
      )

For non-numeric columns:

    data.frame(label = c("A", NA, "C")) |>
      flextable::flextable() |>
      flextable::colformat_char(
        j = "label",
        na_str = "-"
      )

### How do I rename columns?

Rename columns in the data:

    data.frame(old_name = 1:3) |>
      dplyr::rename(`New name` = old_name) |>
      flextable::flextable()

### How do I control column widths?

    data.frame(a = 1:3, b = 4:6, c = 7:9) |>
      flextable::flextable() |>
      flextable::width(j = 1:3, width = c(1, 2, 1))

**Note:**
- `autofit()` is helpful but not always sufficient  

## Layout & Structure

### Can I use merged cells or multi-level headers?

While possible with `flextable`, CSAS accessibility guidance requires:
- no merged cells  
- simple rectangular tables  
- clear headers for all columns  

### My table is too wide—what should I do?

Options:
- reduce number of columns  
- split into multiple tables  
- shorten column names  
- impose a landscape section (side effect: page numbers will need to be manually fixed)

## Accessibility

### What are the key accessibility requirements?

CSAS accessibility guidance requires:
- no merged cells  
- simple rectangular tables  
- clear headers for all columns  

Some `flextable` features should be avoided to meet these requirements.

## Migration from TeX (`kable`)

### Can I directly convert `kable()` tables to `flextable`?

Not directly. Most tables will need to be refactored from `kable()` to `flextable` syntax.

### Where can I find migration examples?

We are building these. Contributions are welcome. Please share your experience converting `kable`'s to `flextable`'s.