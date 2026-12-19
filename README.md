# Fruit Selling Website

A small fruit shop that runs in the browser and on a PHP server. A customer fills in an order form — name, how many apples, oranges and bananas, and a payment method — the page checks the input and keeps a running total as they type, and submitting the order produces a receipt page.

Prices: apples 69¢, oranges 59¢, bananas 39¢. Payment methods: Visa, Master Card, Discover.

## How it works

The program has four source files: `index.html`, `validate.js`, `formAction.php` and `receipt.php`.

**index.html** is the order page and serves as the forefront of the program. It shows the form and gives the user space to enter their input on this page.

**validate.js** takes this input and validates it with JavaScript as it is entered:

- The name has to be non-empty and can only contain letters, numbers and spaces. Anything else shows "You did not enter a valid name."
- Each quantity has to be a number. If it is not, it shows "This is not a number. Please enter a number!" and the total cost shows NaN.
- The total order cost is recalculated on every change: apples × $0.69 + oranges × $0.59 + bananas × $0.39.
- The Submit button stays disabled until the name and all three quantities are valid. When the inputs are all checked and valid, the form is processed after the Submit button is clicked.

**formAction.php** is referenced by the index file after the form is complete. The input is stored and worked on here: the ordered quantities are added to the running totals kept in `order.txt`, a tally of all the fruit sold so far. It then uses the header function of PHP to reference the receipt file, passing the order along in the URL.

**receipt.php** shows the final output properly: the customer name, a table with the quantity, rate and cost of each fruit, the payment method and the total cost.

The pages are styled with Bootstrap. The `bootstrapcss` folder contains the framework files that are compiled and ready to run; the `css` and `js` subfolders contain the CSS and JavaScript frameworks respectively. No custom CSS file was needed, as all the formatting needed was already present in Bootstrap. The fruit icons are the SVG files in `img`.

## Run it

You need PHP (any recent version). The form handling and the receipt are PHP, so opening `index.html` straight from the file system is not enough — serve the folder with PHP's built-in server:

```bash
php -S localhost:8000
```

Then open <http://localhost:8000/index.html> in a browser, fill in the form and submit to see the receipt.

`order.txt` has to sit next to the PHP files. It starts at zero and `formAction.php` updates it on every order.

## Sample order

Name: Alex — 10 apples, 5 oranges, 2 bananas, paying by Visa. The receipt shows:

| Item    | Quantity | Rate  | Cost |
| ------- | -------- | ----- | ---- |
| Apples  | 10       | $0.69 | 6.90 |
| Oranges | 5        | $0.59 | 2.95 |
| Bananas | 2        | $0.39 | 0.78 |

Payment method : visa

Total Cost : 10.63

## Files

- `index.html` — the order form page
- `validate.js` — form validation and the live total cost
- `formAction.php` — takes the submitted order, updates `order.txt`, redirects to the receipt
- `receipt.php` — the receipt page
- `order.txt` — running tally of fruit sold
- `bootstrapcss/` — Bootstrap CSS and JavaScript framework files
- `img/` — fruit icons (farm, apple, orange, banana, harvest)
