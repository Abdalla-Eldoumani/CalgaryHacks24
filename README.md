# Budget Buddy

A small site about personal finance for young Canadians. A team of us made it at CalgaryHacks 2024, over a weekend that February.

It has short pages on TFSAs, FHSAs and the basics of investing. There's a page of sample stock picks where you type in an amount, click a ticker and see what it would come to in five years. The budget tracker is [a separate app](https://budget-buddy-theta.vercel.app/) that a teammate wrote. This site links to it, so its code isn't here.

My part was the landing page, sign-in, the layouts and the budget page. Teammates wrote the investing and savings pages and the dashboard.

This is a hackathon prototype. The content is static and written by the team; nothing on the site is financial advice.

It's made with Next.js, Tailwind and Clerk. Every page is behind Clerk's sign-in, so running it takes your own Clerk keys. The copy we had online has stopped working.

## Limitations

- Stock data and returns are fixed values typed into the page, not fetched from a market API.
- The growth estimate assumes last year's return repeats for five years.
- The "Share on Instagram" button opens instagram.com with the text in the URL; Instagram does not read it.
- Several pages turn off ESLint for the whole file.
