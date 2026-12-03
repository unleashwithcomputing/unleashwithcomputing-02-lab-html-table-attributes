<p align="center">
  <img src="./assets/unleash-with-computing-horizontal-logo.png" alt="UNLEASH WITH COMPUTING" width="800">
</p>

# HTML Table Attributes Lab

## Overview

In the previous lab, you learned how to create basic HTML tables using:

* `<table>`
* `<tr>`
* `<th>`
* `<td>`
* `<thead>`
* `<tbody>`
* `<caption>`

Real-world tables often require more advanced formatting to represent relationships between data clearly.

In this lab, you will practice using HTML table attributes to improve the structure and meaning of tables.

You will enhance the **UNLEASHWITHCOMPUTING Café** menu table by using attributes such as:

* `colspan`
* `rowspan`

The goal is not only to make the table look different, but to understand how table cells can represent more complex information.

---

# Learning Objectives

By completing this lab, you should be able to:

* Use the `colspan` attribute correctly.
* Use the `rowspan` attribute correctly.
* Understand when spanning cells improves data presentation.
* Create tables that represent grouped information.
* Write meaningful and well-structured HTML tables.

---

# Scenario

The UNLEASHWITHCOMPUTING Café wants to improve its menu page.

The current menu table displays individual drinks and prices, but the café wants to add:

* A special announcement row covering the entire table width.
* Categories where one label applies to multiple menu items.

Your task is to update the table structure using HTML table attributes.

---

# Requirements

Your webpage must contain a table that satisfies the following requirements:

## 1. Table Element

The page must contain a `<table>` element.

---

## 2. Table Caption

The table must include a caption describing the menu.

Example:

```html
<caption>
    UNLEASHWITHCOMPUTING Café Menu
</caption>
```

---

## 3. Table Headers

The table must contain header cells using `<th>`.

Headers should describe the information displayed in the table.

Example:

```html
<tr>
    <th>Category</th>
    <th>Drink</th>
    <th>Price</th>
</tr>
```

---

## 4. Use Colspan

The table must contain at least one cell using the `colspan` attribute.

Example:

```html
<td colspan="3">
    Weekend Special Menu
</td>
```

The cell should span multiple columns.

---

## 5. Use Rowspan

The table must contain at least one cell using the `rowspan` attribute.

Example:

```html
<td rowspan="2">
    Coffee
</td>
```

The cell should span multiple rows.

---

## 6. Table Body

The table must contain a `<tbody>` section.

---

## 7. Menu Items

The table should contain multiple menu items with their prices.

Include at least three drinks.

Example:

| Drink         | Price   |
| ------------- | ------- |
| Tea           | KES 150 |
| Coffee        | KES 200 |
| Hot Chocolate | KES 250 |

---

# Starter Code

Your starting file is:

```
starter/index.html
```

The file contains a basic HTML document.

You should modify only the HTML inside this file.

---

# Running Tests

This lab uses the UNLEASHWITHCOMPUTING Testing Framework.

Install dependencies:

```bash
npm install
```

Run the tests:

```bash
npm test
```

The test results will show which requirements have passed or failed.

Example:

```
Passed: 7
Failed: 0

Score: 7/7
Percentage: 100%
```

---

# Tips

* `colspan` combines columns horizontally.
* `rowspan` combines rows vertically.
* Do not use table attributes to create page layouts.
* Tables should represent structured data only.
* Keep your HTML indentation clean and readable.

---

# Submission Checklist

Before considering this lab complete, confirm that:

* [ ] My page contains a table.
* [ ] My table has a caption.
* [ ] My table contains header cells.
* [ ] My table contains a `<tbody>`.
* [ ] I used `colspan`.
* [ ] I used `rowspan`.
* [ ] My table contains multiple menu items.
* [ ] All tests pass.

---

# What You Learned

By completing this lab, you practiced using HTML table attributes to represent more meaningful relationships between data.

These skills will help you create clearer tables when working with:

* Product listings.
* Reports.
* Schedules.
* Pricing information.
* Business data.

In the next lab, you will continue improving webpage content organization by working with HTML forms.
