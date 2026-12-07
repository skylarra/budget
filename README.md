# Paycheck planner

A single-page planner for bills, paycheck set-asides, credit card payments, and what is left each week. There is no server. Bills, income, cards, and spending are saved in this browser.

Each bill shows four dots. Filled dots are the weeks of that bill that should already be in the account, so a bill due next week has three dots filled.

The Spending tab holds weekly buckets such as groceries. Add transactions under a bucket to see what is left of that week's limit.

Download a CSV to keep a backup. Upload that same file to restore it, including on another computer. An older backup without a spending column still loads.

## Host it on GitHub Pages

1. Merge this branch into `main`.
2. On GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`, then save.

The site will be published at `https://skylarra.github.io/budget/`.

## Check the math

```sh
node --test planner.test.js
```
