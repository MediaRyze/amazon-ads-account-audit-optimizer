# Amazon Ads Audit & Optimizer

Six skills for sellers and vendors who advertise on Amazon. Your AI assistant checks the account, sorts search terms, calculates a break-even and a target ACOS from your costs, suggests small bid changes, plans campaigns and looks at a product page before you pay for clicks. You see the dates and the calculation behind every answer, and you learn what was not checked.

ACOS is ad spend divided by the sales that are credited to ads. The skills work with your own target and not with a market average.

This plugin is independent of Amazon. Amazon does not make, sponsor or endorse it.

"Optimizer" means that the skills suggest changes to your own campaigns and product texts. You decide what is used.

## How to start

1. Install the plugin.
2. Give the assistant your data:
   - **From files:** export reports from Seller Central and from the Amazon Ads console (Measurement and Reporting, Reporting) and add them to the chat. You do not need a connector for this.
   - **Live:** set up an MCP connector for Amazon Ads in your AI app. If it can also read your stock, listings and Business Reports, the product page check covers more.
3. Ask a question from the list below. If data is missing, the skill tells you what it needs.

A good first step is the break-even ACOS. The account check and the bid changes can tell you more once this number is known.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Run an Amazon Ads audit and give me a fix list."
- "Go through my search terms. What becomes an exact keyword, and what can I exclude?"
- "I sell a product for 25, it costs me 6 and the Amazon fees are 8.45. How high can my ACOS be?"
- "Which of my bids are too high?"
- "Plan the first campaigns for a new product with 25 a day."
- "Can I start ads for this product page?"

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `amazon-ads-full-check` | "Check my Amazon Ads account" | A fix list in order, with the spend behind each problem |
| `amazon-ads-search-term-sorting` | "Sort my search term report" | Searches for exact match with a starting bid, and searches to exclude |
| `amazon-ads-break-even` | "Set a target ACOS for my product" | Break-even and target ACOS with every step of the calculation |
| `amazon-ads-bid-changes` | "Check my bids" | The bid now, the new bid and the reason, plus rows to leave alone |
| `amazon-ads-campaign-plan` | "Plan my campaigns" | Campaigns with a job, a name, targets, bids and budgets |
| `amazon-ads-product-page` | "Check my Amazon listing" | Ready or fix first, with new texts for what failed |

## What data each skill uses

| Data | Skills |
|---|---|
| Amazon Ads reports on campaigns, search terms, targets, placements and products | `amazon-ads-full-check`, `amazon-ads-search-term-sorting`, `amazon-ads-bid-changes` |
| Keywords, negatives and bids that are set now | `amazon-ads-search-term-sorting`, `amazon-ads-bid-changes` |
| Your price, costs and Amazon fees | `amazon-ads-break-even` |
| Your products, daily budget and the searches you expect | `amazon-ads-campaign-plan` |
| The product page, reviews, stock and Business Reports | `amazon-ads-product-page` |

The skills never need names, addresses or other contact data of customers. Remove them from a file before you add it.

## Stay in control

The plugin consists of text instructions. There is no connector in it, no script and no hook. The connector you set up decides what the assistant can read or change.

Three of the skills only read. The other three can save something if your connector allows it:

- `amazon-ads-search-term-sorting` can add keywords and negatives.
- `amazon-ads-bid-changes` can change bids.
- `amazon-ads-campaign-plan` can create campaigns.

Each of them shows you the present and the new values first and waits for your yes. Then it saves the items one after another and reads each one back. Pausing, renaming and placement adjustments are separate questions. This is an instruction and not a technical lock, so check the permissions of your connector.

## What it does not do

- Nothing runs in the background. No bids change while you are away.
- There are no forecasts of sales, savings or ad positions.
- Product pages are not edited. You get new texts and paste them yourself.
- Amazon DSP campaigns are not covered.

## If something does not work

- **No data:** see if the connector is signed in and has access to the right account and country. You can also add an export.
- **The last days look weak:** an order can be credited to an ad days after the click. That is why the skills leave out the newest days.
- **Many rows are "too little data":** this is common in small accounts. Wait, or choose a longer period.
- **A change is not saved:** some connectors only read. Type the values into the ads console.

## Privacy and support

The plugin does not collect or keep any data. Details are in [PRIVACY.md](PRIVACY.md). Questions and problems are welcome in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
