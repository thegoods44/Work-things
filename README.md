import { useState, useEffect, useRef } from "react";

import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer } from "recharts";
 
const ANTHROPIC_API_URL = "https://api.anthropic.com/v1/messages";
 
const TIME_PERIODS = ["1W", "1M", "3M", "6M", "1Y", "3Y"];
 
function generateMockStockData(ticker, period) {

  const points = { "1W": 7, "1M": 30, "3M": 90, "6M": 180, "1Y": 252, "3Y": 756 };

  const n = points[period] || 30;

  const basePrice = Math.random() * 200 + 50;

  const data = [];

  let price = basePrice;

  const now = new Date();

  for (let i = n; i >= 0; i--) {

    const date = new Date(now);

    date.setDate(date.getDate() - i);

    price = price * (1 + (Math.random() - 0.48) * 0.025);

    data.push({

      date: date.toLocaleDateString("en-US", { month: "short", day: "numeric", year: period === "3Y" ? "numeric" : undefined }),

      price: parseFloat(price.toFixed(2)),

    });

  }

  return data;

}
 
async function callClaude(prompt, systemPrompt) {

  const response = await fetch(ANTHROPIC_API_URL, {

    method: "POST",

    headers: { "Content-Type": "application/json" },

    body: JSON.stringify({

      model: "claude-sonnet-4-20250514",

      max_tokens: 1000,

      system: systemPrompt,

      messages: [{ role: "user", content: prompt }],

    }),

  });

  const data = await response.json();

  return data.content?.[0]?.text || "";

}
 
async function fetchAllCompanyData(query) {

  const baseSystem = `You are a financial research assistant. Provide accurate, concise business intelligence. Today's date is ${new Date().toLocaleDateString("en-US", { month: "long", day: "numeric", year: "numeric" })}. Always respond in valid JSON only with no markdown or explanation.`;
 
  const [snapshotRaw, newsRaw, analystRaw, earningsRaw] = await Promise.all([

    callClaude(

      `Provide a company snapshot for "${query}". Return JSON: { "name": "", "ticker": "", "exchange": "", "sector": "", "industry": "", "hq": "", "founded": "", "employees": "", "website": "", "description": "", "ceo": "", "cfo": "", "coo": "", "leadership": [{"name":"","title":""}], "board": [{"name":"","title":""}], "marketCap": "", "revenue": "", "peRatio": "" }`,

      baseSystem

    ),

    callClaude(

      `List the 6 most significant news articles about "${query}" from the past 90 days. Return JSON array: [{"headline":"","source":"","date":"","summary":"","sentiment":"positive|neutral|negative","url":""}]`,

      baseSystem

    ),

    callClaude(

      `List analyst research coverage for "${query}". Include up to 8 analysts. Return JSON array: [{"firm":"","analyst":"","rating":"","priceTarget":"","date":"","note":""}]`,

      baseSystem

    ),

    callClaude(

      `Provide the latest earnings data for "${query}". Return JSON: { "quarter": "", "reportDate": "", "epsActual": "", "epsEstimate": "", "revenueActual": "", "revenueEstimate": "", "yoyGrowth": "", "guidance": "", "highlights": ["","",""], "nextEarningsDate": "" }`,

      baseSystem

    ),

  ]);
 
  const parse = (raw) => {

    try {

      const cleaned = raw.replace(/```json|```/g, "").trim();

      return JSON.parse(cleaned);

    } catch {

      return null;

    }

  };
 
  return {

    snapshot: parse(snapshotRaw),

    news: parse(newsRaw),

    analyst: parse(analystRaw),

    earnings: parse(earningsRaw),

  };

}
 
const SentimentBadge = ({ sentiment }) => {

  const colors = {

    positive: "bg-emerald-100 text-emerald-700",

    neutral: "bg-slate-100 text-slate-600",

    negative: "bg-red-100 text-red-600",

  };

  return (
<span className={`text-xs px-2 py-0.5 rounded-full font-medium ${colors[sentiment] || colors.neutral}`}>

      {sentiment}
</span>

  );

};
 
const RatingBadge = ({ rating }) => {

  const r = rating?.toLowerCase();

  const colors = r?.includes("buy") || r?.includes("outperform") || r?.includes("overweight")

    ? "bg-emerald-100 text-emerald-700 border-emerald-200"

    : r?.includes("sell") || r?.includes("underperform") || r?.includes("underweight")

    ? "bg-red-100 text-red-600 border-red-200"

    : "bg-amber-100 text-amber-700 border-amber-200";

  return (
<span className={`text-xs px-2 py-1 rounded border font-semibold ${colors}`}>{rating}</span>

  );

};
 
const Section = ({ title, icon, children, className = "" }) => (
<div className={`bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden ${className}`}>
<div className="px-6 py-4 border-b border-slate-100 flex items-center gap-2.5">
<span className="text-lg">{icon}</span>
<h2 className="font-semibold text-slate-800 text-sm tracking-wide uppercase">{title}</h2>
</div>
<div className="p-6">{children}</div>
</div>

);
 
const Skeleton = ({ className = "" }) => (
<div className={`bg-slate-100 animate-pulse rounded ${className}`} />

);
 
export default function App() {

  const [query, setQuery] = useState("");

  const [inputValue, setInputValue] = useState("");

  const [loading, setLoading] = useState(false);

  const [data, setData] = useState(null);

  const [error, setError] = useState(null);

  const [stockPeriod, setStockPeriod] = useState("3M");

  const [stockData, setStockData] = useState([]);

  const [activeTab, setActiveTab] = useState("overview");

  const inputRef = useRef(null);
 
  useEffect(() => {

    if (data?.snapshot?.ticker) {

      setStockData(generateMockStockData(data.snapshot.ticker, stockPeriod));

    }

  }, [stockPeriod, data]);
 
  const handleSearch = async (e) => {

    e.preventDefault();

    if (!inputValue.trim()) return;

    setLoading(true);

    setError(null);

    setData(null);

    setQuery(inputValue.trim());

    setActiveTab("overview");

    try {

      const result = await fetchAllCompanyData(inputValue.trim());

      setData(result);

      if (result?.snapshot?.ticker) {

        setStockData(generateMockStockData(result.snapshot.ticker, stockPeriod));

      }

    } catch (err) {

      setError("Failed to fetch company data. Please try again.");

    } finally {

      setLoading(false);

    }

  };
 
  const tabs = [

    { id: "overview", label: "Overview", icon: "🏢" },

    { id: "stock", label: "Stock", icon: "📈" },

    { id: "news", label: "News", icon: "📰" },

    { id: "analysts", label: "Analysts", icon: "🔍" },

    { id: "earnings", label: "Earnings", icon: "💰" },

  ];
 
  const snap = data?.snapshot;

  const currentPrice = stockData[stockData.length - 1]?.price;

  const firstPrice = stockData[0]?.price;

  const priceChange = currentPrice && firstPrice ? ((currentPrice - firstPrice) / firstPrice * 100).toFixed(2) : null;

  const isPositive = priceChange >= 0;
 
  return (
<div style={{ fontFamily: "'DM Sans', 'Segoe UI', sans-serif", minHeight: "100vh", background: "linear-gradient(135deg, #f0f4ff 0%, #fafafa 60%, #f0fdf4 100%)" }}>
<style>{`

        @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=Syne:wght@700;800&display=swap%27);

        * { box-sizing: border-box; margin: 0; padding: 0; }

        body { margin: 0; }

        .tab-active { background: white; box-shadow: 0 1px 3px rgba(0,0,0,0.1); color: #1e293b; }

        .tab-inactive { color: #64748b; }

        .tab-inactive:hover { color: #334155; background: rgba(255,255,255,0.5); }

        input:focus { outline: none; }

        .search-btn:hover { background: #2563eb; transform: translateY(-1px); box-shadow: 0 4px 12px rgba(59,130,246,0.4); }

        .search-btn { transition: all 0.15s ease; }

        .card-hover:hover { transform: translateY(-2px); box-shadow: 0 8px 25px rgba(0,0,0,0.08); transition: all 0.2s ease; }

        .card-hover { transition: all 0.2s ease; }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

        .fade-in { animation: fadeIn 0.4s ease forwards; }

        ::-webkit-scrollbar { width: 6px; }

        ::-webkit-scrollbar-track { background: #f1f5f9; }

        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 3px; }

      `}</style>
 
      {/* Header */}
<header style={{ background: "rgba(255,255,255,0.85)", backdropFilter: "blur(12px)", borderBottom: "1px solid #e2e8f0", position: "sticky", top: 0, zIndex: 50 }}>
<div style={{ maxWidth: 1280, margin: "0 auto", padding: "0 24px", height: 64, display: "flex", alignItems: "center", justifyContent: "space-between" }}>
<div style={{ display: "flex", alignItems: "center", gap: 10 }}>
<div style={{ width: 32, height: 32, background: "linear-gradient(135deg, #3b82f6, #6366f1)", borderRadius: 8, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 16 }}>📊</div>
<span style={{ fontFamily: "'Syne', sans-serif", fontWeight: 800, fontSize: 18, color: "#1e293b", letterSpacing: "-0.5px" }}>ProspectIQ</span>
<span style={{ background: "#dbeafe", color: "#2563eb", fontSize: 10, fontWeight: 600, padding: "2px 8px", borderRadius: 20, textTransform: "uppercase", letterSpacing: "0.5px" }}>Beta</span>
</div>
<div style={{ fontSize: 13, color: "#94a3b8" }}>AI-Powered Business Intelligence</div>
</div>
</header>
 
      {/* Search Hero */}
<div style={{ background: "linear-gradient(135deg, #1e293b 0%, #0f172a 100%)", padding: "48px 24px" }}>
<div style={{ maxWidth: 700, margin: "0 auto", textAlign: "center" }}>
<h1 style={{ fontFamily: "'Syne', sans-serif", fontSize: 36, fontWeight: 800, color: "white", marginBottom: 8, letterSpacing: "-1px" }}>

            Research Any Company Instantly
</h1>
<p style={{ color: "#94a3b8", fontSize: 16, marginBottom: 32 }}>

            Type a company name or stock ticker to generate a full intelligence briefing
</p>
<form onSubmit={handleSearch} style={{ display: "flex", gap: 12, maxWidth: 560, margin: "0 auto" }}>
<div style={{ flex: 1, position: "relative" }}>
<span style={{ position: "absolute", left: 16, top: "50%", transform: "translateY(-50%)", fontSize: 18 }}>🔍</span>
<input

                ref={inputRef}

                value={inputValue}

                onChange={(e) => setInputValue(e.target.value)}

                placeholder="Apple, AAPL, Microsoft, TSLA..."

                style={{ width: "100%", padding: "14px 16px 14px 46px", borderRadius: 12, border: "2px solid rgba(255,255,255,0.1)", background: "rgba(255,255,255,0.08)", color: "white", fontSize: 15, backdropFilter: "blur(10px)" }}

              />
</div>
<button

              type="submit"

              disabled={loading}

              className="search-btn"

              style={{ padding: "14px 28px", background: "#3b82f6", color: "white", border: "none", borderRadius: 12, fontWeight: 600, fontSize: 15, cursor: loading ? "not-allowed" : "pointer", opacity: loading ? 0.7 : 1, whiteSpace: "nowrap" }}
>

              {loading ? "Searching..." : "Research →"}
</button>
</form>

          {query && !loading && (
<p style={{ color: "#64748b", fontSize: 13, marginTop: 16 }}>

              Showing results for <span style={{ color: "#93c5fd", fontWeight: 600 }}>{query}</span>
</p>

          )}
</div>
</div>
 
      {/* Main Content */}
<div style={{ maxWidth: 1280, margin: "0 auto", padding: "32px 24px" }}>
 
        {/* Loading State */}

        {loading && (
<div className="fade-in">
<div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 16, marginBottom: 24 }}>

              {[...Array(4)].map((_, i) => <Skeleton key={i} className="" style={{ height: 100, borderRadius: 16 }} />)}
</div>
<div style={{ display: "grid", gridTemplateColumns: "2fr 1fr", gap: 16 }}>
<Skeleton style={{ height: 400, borderRadius: 16 }} />
<Skeleton style={{ height: 400, borderRadius: 16 }} />
</div>
<div style={{ marginTop: 24, textAlign: "center", color: "#64748b", fontSize: 14 }}>
<div style={{ display: "inline-flex", alignItems: "center", gap: 8, background: "white", padding: "12px 20px", borderRadius: 30, border: "1px solid #e2e8f0", boxShadow: "0 2px 8px rgba(0,0,0,0.06)" }}>
<span>🤖</span> AI is researching {query}... This may take 15–30 seconds
</div>
</div>
</div>

        )}
 
        {/* Error State */}

        {error && (
<div style={{ background: "#fef2f2", border: "1px solid #fecaca", borderRadius: 16, padding: 24, textAlign: "center", color: "#dc2626" }}>
<div style={{ fontSize: 32, marginBottom: 8 }}>⚠️</div>
<div>{error}</div>
</div>

        )}
 
        {/* Empty State */}

        {!loading && !data && !error && (
<div style={{ textAlign: "center", padding: "80px 24px", color: "#94a3b8" }}>
<div style={{ fontSize: 64, marginBottom: 16 }}>🏢</div>
<h3 style={{ fontSize: 20, fontWeight: 600, color: "#64748b", marginBottom: 8 }}>Search for a company to begin</h3>
<p style={{ fontSize: 14 }}>Try searching for Apple, Tesla, JPMorgan, or any public company</p>
<div style={{ display: "flex", justifyContent: "center", gap: 8, marginTop: 24, flexWrap: "wrap" }}>

              {["Apple (AAPL)", "Tesla (TSLA)", "JPMorgan (JPM)", "Nvidia (NVDA)", "Amazon (AMZN)"].map(s => (
<button key={s} onClick={() => { setInputValue(s.split(" ")[0]); inputRef.current?.focus(); }}

                  style={{ padding: "8px 16px", background: "white", border: "1px solid #e2e8f0", borderRadius: 20, fontSize: 13, cursor: "pointer", color: "#475569", fontWeight: 500 }}>

                  {s}
</button>

              ))}
</div>
</div>

        )}
 
        {/* Results */}

        {!loading && data && snap && (
<div className="fade-in">

            {/* Company Header */}
<div style={{ background: "white", borderRadius: 20, border: "1px solid #e2e8f0", padding: "24px 28px", marginBottom: 20, display: "flex", justifyContent: "space-between", alignItems: "flex-start", flexWrap: "wrap", gap: 16, boxShadow: "0 2px 8px rgba(0,0,0,0.04)" }}>
<div>
<div style={{ display: "flex", alignItems: "center", gap: 12, marginBottom: 6 }}>
<h2 style={{ fontFamily: "'Syne', sans-serif", fontSize: 26, fontWeight: 800, color: "#0f172a" }}>{snap.name}</h2>
<span style={{ background: "#dbeafe", color: "#1d4ed8", padding: "3px 10px", borderRadius: 6, fontSize: 13, fontWeight: 700 }}>{snap.ticker}</span>
<span style={{ background: "#f1f5f9", color: "#64748b", padding: "3px 10px", borderRadius: 6, fontSize: 12 }}>{snap.exchange}</span>
</div>
<div style={{ color: "#64748b", fontSize: 14 }}>{snap.sector} · {snap.industry} · {snap.hq}</div>
</div>
<div style={{ display: "flex", gap: 20, flexWrap: "wrap" }}>

                {[

                  { label: "Market Cap", value: snap.marketCap },

                  { label: "Revenue", value: snap.revenue },

                  { label: "P/E Ratio", value: snap.peRatio },

                  { label: "Employees", value: snap.employees },

                ].map(m => (
<div key={m.label} style={{ textAlign: "right" }}>
<div style={{ fontSize: 11, color: "#94a3b8", textTransform: "uppercase", letterSpacing: "0.5px", marginBottom: 2 }}>{m.label}</div>
<div style={{ fontSize: 16, fontWeight: 700, color: "#1e293b" }}>{m.value || "—"}</div>
</div>

                ))}
</div>
</div>
 
            {/* Tabs */}
<div style={{ background: "#f1f5f9", borderRadius: 14, padding: 4, display: "inline-flex", gap: 2, marginBottom: 20 }}>

              {tabs.map(tab => (
<button key={tab.id} onClick={() => setActiveTab(tab.id)}

                  className={activeTab === tab.id ? "tab-active" : "tab-inactive"}

                  style={{ padding: "8px 18px", borderRadius: 10, border: "none", fontWeight: 500, fontSize: 14, cursor: "pointer", display: "flex", alignItems: "center", gap: 6, background: "transparent" }}>

                  {tab.icon} {tab.label}
</button>

              ))}
</div>
 
            {/* OVERVIEW TAB */}

            {activeTab === "overview" && (
<div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
<Section title="About" icon="📋">
<p style={{ color: "#475569", lineHeight: 1.7, fontSize: 14 }}>{snap.description}</p>
<div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, marginTop: 16 }}>

                    {[

                      { label: "Founded", value: snap.founded },

                      { label: "Headquarters", value: snap.hq },

                      { label: "Website", value: snap.website },

                      { label: "CEO", value: snap.ceo },

                    ].map(f => (
<div key={f.label} style={{ background: "#f8fafc", borderRadius: 10, padding: "10px 14px" }}>
<div style={{ fontSize: 11, color: "#94a3b8", textTransform: "uppercase", marginBottom: 3 }}>{f.label}</div>
<div style={{ fontSize: 13, fontWeight: 600, color: "#334155" }}>{f.value || "—"}</div>
</div>

                    ))}
</div>
</Section>
 
                <Section title="Leadership Team" icon="👤">
<div style={{ display: "flex", flexDirection: "column", gap: 10 }}>

                    {(snap.leadership?.length ? snap.leadership : [

                      { name: snap.ceo, title: "Chief Executive Officer" },

                      { name: snap.cfo, title: "Chief Financial Officer" },

                      { name: snap.coo, title: "Chief Operating Officer" },

                    ].filter(l => l.name)).map((leader, i) => (
<div key={i} style={{ display: "flex", alignItems: "center", gap: 12, padding: "10px 14px", background: "#f8fafc", borderRadius: 10 }}>
<div style={{ width: 36, height: 36, background: `hsl(${i * 60 + 200}, 70%, 90%)`, borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 14, fontWeight: 700, color: `hsl(${i * 60 + 200}, 50%, 40%)`, flexShrink: 0 }}>

                          {leader.name?.[0]}
</div>
<div>
<div style={{ fontSize: 13, fontWeight: 600, color: "#1e293b" }}>{leader.name}</div>
<div style={{ fontSize: 12, color: "#64748b" }}>{leader.title}</div>
</div>
</div>

                    ))}
</div>
</Section>
 
                <Section title="Board of Directors" icon="🏛️" className="col-span-2" style={{ gridColumn: "1 / -1" }}>
<div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(220px, 1fr))", gap: 10 }}>

                    {(snap.board || []).map((member, i) => (
<div key={i} className="card-hover" style={{ padding: "12px 16px", background: "#f8fafc", borderRadius: 12, border: "1px solid #e2e8f0" }}>
<div style={{ fontSize: 13, fontWeight: 600, color: "#1e293b", marginBottom: 2 }}>{member.name}</div>
<div style={{ fontSize: 12, color: "#64748b" }}>{member.title}</div>
</div>

                    ))}
</div>
</Section>
</div>

            )}
 
            {/* STOCK TAB */}

            {activeTab === "stock" && (
<Section title={`${snap.name} Stock Price`} icon="📈">
<div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 24, flexWrap: "wrap", gap: 12 }}>
<div>
<div style={{ fontSize: 36, fontWeight: 800, color: "#0f172a", fontFamily: "'Syne', sans-serif" }}>

                      ${currentPrice?.toFixed(2)}
</div>

                    {priceChange !== null && (
<div style={{ color: isPositive ? "#059669" : "#dc2626", fontWeight: 600, fontSize: 15 }}>

                        {isPositive ? "▲" : "▼"} {Math.abs(priceChange)}% ({stockPeriod})
</div>

                    )}
<div style={{ color: "#94a3b8", fontSize: 12, marginTop: 4 }}>

                      ⚠️ Simulated chart for demo. Connect to a market data API for live prices.
</div>
</div>
<div style={{ display: "flex", gap: 4, background: "#f1f5f9", padding: 4, borderRadius: 10 }}>

                    {TIME_PERIODS.map(p => (
<button key={p} onClick={() => setStockPeriod(p)}

                        style={{ padding: "6px 14px", borderRadius: 8, border: "none", cursor: "pointer", fontWeight: 600, fontSize: 13, background: stockPeriod === p ? "white" : "transparent", color: stockPeriod === p ? "#1e293b" : "#64748b", boxShadow: stockPeriod === p ? "0 1px 3px rgba(0,0,0,0.1)" : "none" }}>

                        {p}
</button>

                    ))}
</div>
</div>
<ResponsiveContainer width="100%" height={320}>
<LineChart data={stockData}>
<CartesianGrid strokeDasharray="3 3" stroke="#f1f5f9" />
<XAxis dataKey="date" tick={{ fontSize: 11, fill: "#94a3b8" }} tickLine={false} interval="preserveStartEnd" />
<YAxis tick={{ fontSize: 11, fill: "#94a3b8" }} tickLine={false} axisLine={false} tickFormatter={v => `$${v}`} domain={['auto', 'auto']} />
<Tooltip formatter={(v) => [`$${v}`, "Price"]} contentStyle={{ borderRadius: 10, border: "1px solid #e2e8f0", fontSize: 13 }} />
<Line type="monotone" dataKey="price" stroke={isPositive ? "#059669" : "#dc2626"} strokeWidth={2.5} dot={false} />
</LineChart>
</ResponsiveContainer>
</Section>

            )}
 
            {/* NEWS TAB */}

            {activeTab === "news" && (
<Section title="Recent Media Coverage (90 Days)" icon="📰">
<div style={{ display: "flex", flexDirection: "column", gap: 14 }}>

                  {(data.news || []).map((item, i) => (
<div key={i} className="card-hover" style={{ padding: "16px 20px", background: "#f8fafc", borderRadius: 14, border: "1px solid #e2e8f0" }}>
<div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start", marginBottom: 6, gap: 12 }}>
<h3 style={{ fontSize: 14, fontWeight: 600, color: "#1e293b", lineHeight: 1.4, flex: 1 }}>{item.headline}</h3>
<SentimentBadge sentiment={item.sentiment} />
</div>
<p style={{ fontSize: 13, color: "#64748b", lineHeight: 1.6, marginBottom: 10 }}>{item.summary}</p>
<div style={{ display: "flex", alignItems: "center", gap: 10 }}>
<span style={{ fontSize: 12, fontWeight: 600, color: "#3b82f6" }}>{item.source}</span>
<span style={{ color: "#cbd5e1", fontSize: 12 }}>·</span>
<span style={{ fontSize: 12, color: "#94a3b8" }}>{item.date}</span>
</div>
</div>

                  ))}
</div>
</Section>

            )}
 
            {/* ANALYSTS TAB */}

            {activeTab === "analysts" && (
<Section title="Research Analyst Coverage" icon="🔍">
<div style={{ overflowX: "auto" }}>
<table style={{ width: "100%", borderCollapse: "collapse", fontSize: 14 }}>
<thead>
<tr style={{ borderBottom: "2px solid #f1f5f9" }}>

                        {["Firm", "Analyst", "Rating", "Price Target", "Date", "Note"].map(h => (
<th key={h} style={{ textAlign: "left", padding: "10px 14px", color: "#94a3b8", fontWeight: 600, fontSize: 11, textTransform: "uppercase", letterSpacing: "0.5px" }}>{h}</th>

                        ))}
</tr>
</thead>
<tbody>

                      {(data.analyst || []).map((a, i) => (
<tr key={i} style={{ borderBottom: "1px solid #f8fafc" }} className="card-hover">
<td style={{ padding: "12px 14px", fontWeight: 600, color: "#1e293b" }}>{a.firm}</td>
<td style={{ padding: "12px 14px", color: "#475569" }}>{a.analyst}</td>
<td style={{ padding: "12px 14px" }}><RatingBadge rating={a.rating} /></td>
<td style={{ padding: "12px 14px", fontWeight: 700, color: "#059669" }}>{a.priceTarget}</td>
<td style={{ padding: "12px 14px", color: "#94a3b8" }}>{a.date}</td>
<td style={{ padding: "12px 14px", color: "#64748b", maxWidth: 260 }}>{a.note}</td>
</tr>

                      ))}
</tbody>
</table>
</div>
</Section>

            )}
 
            {/* EARNINGS TAB */}

            {activeTab === "earnings" && data.earnings && (
<div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }}>
<Section title={`Latest Earnings — ${data.earnings.quarter}`} icon="💰">
<div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, marginBottom: 16 }}>

                    {[

                      { label: "EPS (Actual)", value: data.earnings.epsActual, sub: `Est. ${data.earnings.epsEstimate}` },

                      { label: "Revenue (Actual)", value: data.earnings.revenueActual, sub: `Est. ${data.earnings.revenueEstimate}` },

                      { label: "YoY Growth", value: data.earnings.yoyGrowth, highlight: true },

                      { label: "Report Date", value: data.earnings.reportDate },

                    ].map(m => (
<div key={m.label} style={{ background: "#f8fafc", borderRadius: 12, padding: "14px 16px", border: "1px solid #e2e8f0" }}>
<div style={{ fontSize: 11, color: "#94a3b8", textTransform: "uppercase", letterSpacing: "0.5px", marginBottom: 4 }}>{m.label}</div>
<div style={{ fontSize: 20, fontWeight: 800, color: m.highlight ? "#059669" : "#0f172a", fontFamily: "'Syne', sans-serif" }}>{m.value || "—"}</div>

                        {m.sub && <div style={{ fontSize: 11, color: "#94a3b8", marginTop: 2 }}>{m.sub}</div>}
</div>

                    ))}
</div>
<div style={{ background: "#f0fdf4", border: "1px solid #bbf7d0", borderRadius: 12, padding: "14px 16px" }}>
<div style={{ fontSize: 12, fontWeight: 600, color: "#059669", marginBottom: 4, textTransform: "uppercase" }}>Management Guidance</div>
<div style={{ fontSize: 14, color: "#166534" }}>{data.earnings.guidance || "—"}</div>
</div>
</Section>
 
                <Section title="Earnings Highlights" icon="✨">
<div style={{ marginBottom: 20 }}>

                    {(data.earnings.highlights || []).map((h, i) => (
<div key={i} style={{ display: "flex", gap: 12, padding: "10px 0", borderBottom: i < (data.earnings.highlights?.length - 1) ? "1px solid #f1f5f9" : "none" }}>
<div style={{ width: 24, height: 24, background: "#dbeafe", borderRadius: "50%", display: "flex", alignItems: "center", justifyContent: "center", fontSize: 12, flexShrink: 0, color: "#2563eb", fontWeight: 700 }}>{i + 1}</div>
<p style={{ fontSize: 14, color: "#475569", lineHeight: 1.6 }}>{h}</p>
</div>

                    ))}
</div>
<div style={{ background: "#fef9c3", border: "1px solid #fde047", borderRadius: 12, padding: "14px 16px" }}>
<div style={{ fontSize: 12, fontWeight: 600, color: "#854d0e", textTransform: "uppercase", marginBottom: 4 }}>Next Earnings Date</div>
<div style={{ fontSize: 16, fontWeight: 700, color: "#713f12" }}>{data.earnings.nextEarningsDate || "TBD"}</div>
</div>
</Section>
</div>

            )}
</div>

        )}
</div>
 
      {/* Footer */}
<footer style={{ borderTop: "1px solid #e2e8f0", padding: "20px 24px", textAlign: "center", color: "#94a3b8", fontSize: 12, marginTop: 40 }}>

        Powered by Claude AI · Data is AI-generated for research purposes. Always verify with primary sources. · ProspectIQ Beta
</footer>
</div>

  );

}
 
