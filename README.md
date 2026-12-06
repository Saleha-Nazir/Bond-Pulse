# FINOVEXA — Pakistan Bond Market Intelligence

A Python + Streamlit application focused on Pakistan's government securities market.

## Included modules
- Market dashboard with numeric latest-yield indicators, observation counts, latest available auction table, and recent market movement.
- Historical auction-yield trends for Market Treasury Bills (MTBs) and Pakistan Investment Bonds (PIBs), with 1, 3, 5, 10-year and full-history ranges.
- Yield-curve view using the latest available auction observation by tenor.
- Bond valuation calculator for theoretical fixed-coupon bond price, current yield, coupon cash flow, and premium/discount.
- Fixed-income comparison workspace for selected Pakistani government-security yield series.
- Auction data explorer with filters and CSV export.
- Beginner glossary covering Pakistani fixed-income terminology.
- Explicit Dark and Light themes with theme-aware text, controls, metrics, data tables, and Matplotlib chart styling.

## Data provenance and important distinction
The app loads historical Pakistan government-securities auction observations from the OpenDoc Pakistan normalized archive, which documents its source files as State Bank of Pakistan (SBP) Market Treasury Bill and Pakistan Investment Bond auction workbooks. The archive contains auction observations, not continuous daily secondary-market prices. The application labels the data accordingly and does not invent missing prices, yields, trading volumes, or dates.

Official source references:
- SBP / InvestPak auction history: https://investpak.sbp.org.pk/auctions_historical_data/pages
- SBP MTB historical workbook: https://www.sbp.org.pk/assets/document/tb.xlsx
- SBP PIB fixed-coupon historical workbook: https://www.sbp.org.pk/assets/document/Pakinvestbonds.xlsx
- SBP secondary-market benchmark explanation (PKRV): https://investpak.sbp.org.pk/secondary_market_trading/pages
- Normalized historical archive: https://huggingface.co/datasets/opendoc-pakistan/pakistan_government_securities_auctions

The archive is refreshed from its published repository on app cache expiry (six hours). If the data host is unavailable or its schema changes, the app displays an error rather than fabricating values. Auction yields are not live quotes. A proper secondary-market daily chart requires daily PKRV/secondary-market data, which is a separate series from auction yields.

## Run locally
1. Install Python 3.10 or newer.
2. Extract the ZIP file.
3. Open a terminal in the extracted folder.
4. Install packages:
   `pip install -r requirements.txt`
5. Start:
   `streamlit run app.py`

## Deploy on Streamlit Community Cloud
1. Upload `app.py`, `requirements.txt`, and `README.md` to a GitHub repository.
2. Create a Streamlit Community Cloud app.
3. Select `app.py` as the main file.
4. Deploy. The app needs outbound internet access to retrieve the historical auction CSV archive.

## Methodology and limitations
- Yield trends use actual published auction observations by date and tenor.
- Time-range controls filter the underlying records and therefore change the plotted results and statistics.
- The moving average is calculated from actual observations within each tenor series.
- The yield curve uses the latest available observation for each tenor; dates can differ between tenors and are shown.
- The bond calculator produces a theoretical discounted-cash-flow price from user-entered assumptions. It is not an observed market quote.
- The portfolio builder compares yield changes; it does not claim to calculate total-return portfolio optimization because complete daily bond price and coupon-reinvestment series are not provided by auction-yield data.
- Auction yields are primary-market data. Secondary-market PKRV rates and bond trading prices are distinct and should not be conflated.
- This is an educational decision-support tool, not personalized financial advice or a trading platform.
