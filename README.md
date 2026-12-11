# Bankist App

A minimalist banking app UI used to practise **JavaScript array methods** (`map`, `filter`, `reduce`, `find`, `findIndex`, `some`, `sort`) and DOM manipulation.

![Bankist flowchart](Bankist-flowchart.png)

## Features

- Log in with username and PIN
- Balance, incomes, outcomes and interest summary
- Transfer money between accounts
- Request a loan (granted if any deposit is at least 10% of the amount)
- Sort transactions
- Close an account

## Demo accounts

| User | PIN |
|---|---|
| `js` | 1111 |
| `jd` | 2222 |
| `stw` | 3333 |
| `ss` | 4444 |

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Credits

Based on the Bankist project from Jonas Schmedtmann's *The Complete JavaScript Course*. The UI was provided by the course; the application logic is my implementation.

## License

MIT
