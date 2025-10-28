
# Sei dashboard

Uses DeFiLlama for Sei TVL and GeckoTerminal for trending pools on Sei.

## Run locally
1. Install Node.js (LTS) from nodejs.org
2. In this folder, run:
   ```
   npm i
   npm run dev
   ```
3. Open http://localhost:3000

## Deploy to Vercel
After you push this folder to a public GitHub repo, click the button:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=YOUR_GITHUB_REPO_URL&project-name=sei-dashboard&repository-name=sei-dashboard)

Replace `YOUR_GITHUB_REPO_URL` with your repo link, for example:
`https://github.com/only1temmytope-byte/sei-dashboard`

## Data
- TVL: https://api.llama.fi/v2/historicalChainTvl/Sei
- Trending: https://api.geckoterminal.com/api/v2/networks/sei/trending_pools?per_page=20
