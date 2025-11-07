# app.py
import streamlit as st
import pandas as pd
import yfinance as yf
import requests
import xml.etree.ElementTree as ET
from datetime import date, timedelta

st.set_page_config(page_title="Nifty & Sensex Dashboard", layout="wide")
st.title("📊 Nifty 50 & Sensex Dashboard")

# --- Settings
INDEXES = {
    "Nifty 50": "^NSEI",   # Yahoo: Nifty
    "Sensex": "^BSESN"     # Yahoo: Sensex
}

# --- Helper: download index data
@st.cache_data
def get_index_history(ticker, period="6mo", interval="1d"):
    t = yf.Ticker(ticker)
    hist = t.history(period=period, interval=interval)
    hist.index = hist.index.tz_localize(None)
    return hist

# --- Show index cards
cols = st.columns(len(INDEXES))
for col, (name, ticker) in zip(cols, INDEXES.items()):
    with col:
        data = get_index_history(ticker, period="5d", interval="1d")
        if not data.empty:
            last = data['Close'].iloc[-1]
            prev = data['Close'].iloc[-2] if len(data) > 1 else last
            change = last - prev
            pct = (change / prev) * 100 if prev != 0 else 0
            st.metric(label=f"{name} ({ticker})", value=f"{last:,.2f}", delta=f"{pct:.2f}%")
        else:
            st.write(f"No data for {ticker}")

# --- Choose index to plot
st.markdown("---")
selected_index = st.selectbox("Select index to view history", list(INDEXES.keys()), index=0)
period = st.selectbox("Period", ["1mo", "3mo", "6mo", "1y", "2y"], index=2)
interval = st.selectbox("Interval", ["1d", "1wk", "1mo"], index=0)

hist = get_index_history(INDEXES[selected_index], period=period, interval=interval)
st.line_chart(hist['Close'])

# --- Constituents Example
st.markdown("---")
st.header("Nifty 50 Constituents (Example)")

nifty_example = [
    "RELIANCE.NS","HDFCBANK.NS","ICICIBANK.NS","TCS.NS","INFY.NS","KOTAKBANK.NS",
    "HINDUNILVR.NS","SBIN.NS","LT.NS","AXISBANK.NS"
]

@st.cache_data
def fetch_quotes(ticker_list):
    df = yf.download(ticker_list, period="5d", interval="1d", progress=False)
    if isinstance(df.columns, pd.MultiIndex):
        closes = df['Close'].iloc[-1]
    else:
        closes = df['Close']
    return closes

demo_list = nifty_example[:10]
with st.spinner("Fetching latest prices..."):
    closes = fetch_quotes(demo_list)

prices_df = pd.DataFrame({
    "Ticker": list(closes.index),
    "Last Close": [f"{v:,.2f}" for v in closes.values]
})
st.dataframe(prices_df)

# --- Related News Section (No feedparser)
st.markdown("---")
st.header(f"📰 Latest News related to {selected_index}")

@st.cache_data(ttl=300)
def get_related_news(query):
    """Fetch Google News RSS headlines (no feedparser needed)."""
    query = query.replace(" ", "+")
    url = f"https://news.google.com/rss/search?q={query}+stock+india&hl=en-IN&gl=IN&ceid=IN:en"
    headers = {"User-Agent": "Mozilla/5.0"}
    response = requests.get(url, headers=headers, timeout=10)

    articles = []
    try:
        root = ET.fromstring(response.content)
        for item in root.findall(".//item")[:8]:
            title = item.find("title").text if item.find("title") is not None else ""
            link = item.find("link").text if item.find("link") is not None else ""
            pub_date = item.find("pubDate").text if item.find("pubDate") is not None else ""
            articles.append({"title": title, "link": link, "published": pub_date})
    except Exception as e:
        st.error(f"Failed to parse news feed: {e}")

    return pd.DataFrame(articles)

# --- Display News
news_df = get_related_news(selected_index)
if news_df.empty:
    st.info("No news found right now. Try again later.")
else:
    for _, row in news_df.iterrows():
        st.markdown(f"**[{row['title']}]({row['link']})**")
        st.caption(f"🕒 {row['published']}")
        st.markdown("---")

st.caption("*Note: News is fetched from Google News RSS feed (public data source).*")
