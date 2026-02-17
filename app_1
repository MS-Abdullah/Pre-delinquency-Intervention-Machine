import plotly.graph_objects as go
from dash import Dash, html, dcc, callback_context
from dash.dependencies import Input, Output, State, ALL
from dash.exceptions import PreventUpdate
import pandas as pd
import numpy as np
import json

app = Dash(__name__)
app.config.suppress_callback_exceptions = True

# ─── Default Financial Data ─────────────────────────────────────────────────
DEFAULT_DATA = {
    'dates': pd.date_range('2026-01-01', periods=30, freq='D').strftime('%b %d').tolist(),
    'income': [50000,0,52000,0,48000,0,51000,0,53000,0,49000,0,52000,0,
               50000,0,54000,0,47000,0,51000,0,53000,0,49000,0,52000,0,50000,0],
    'expenses': [12000,15000,11000,18000,13000,16000,14000,12000,17000,15000,
                 13000,19000,11000,16000,14000,18000,12000,15000,17000,13000,
                 14000,16000,12000,18000,15000,11000,16000,13000,17000,14000],
    'delinquency_risk': [2,15,1,25,5,20,8,3,22,12,6,28,2,18,7,24,4,14,21,9,
                         5,19,3,23,11,1,17,6,20,8],
    'savings': [5000,4800,5200,4500,5500,5100,4900,5300,5000,5400,
                4700,5100,5300,4900,5200,5000,5600,4800,5100,5300,
                5200,4900,5400,5100,5300,5000,5200,4800,5100,5300]
}

TRANSACTIONS = [
    {"name": "EMI Payment - Car Loan",  "date": "Jan 15, 2026 at 09:30", "amount": "-₹12,500", "type": "debit",  "icon": "🚗"},
    {"name": "Salary Credit",           "date": "Jan 10, 2026 at 08:00", "amount": "+₹52,000", "type": "credit", "icon": "💰"},
    {"name": "Electricity Bill",         "date": "Jan 08, 2026 at 11:15", "amount": "-₹3,200",  "type": "debit",  "icon": "⚡"},
    {"name": "Insurance Premium",        "date": "Jan 05, 2026 at 14:22", "amount": "-₹8,400",  "type": "debit",  "icon": "🛡️"},
    {"name": "Freelance Income",         "date": "Jan 03, 2026 at 16:45", "amount": "+₹15,000", "type": "credit", "icon": "💻"},
]

PLANNING_GOALS = [
    {"name": "Emergency Fund",    "current": 45000,  "target": 100000, "color": "#00D4AA"},
    {"name": "Home Loan Prepay",  "current": 120000, "target": 500000, "color": "#FFD23F"},
    {"name": "Education Fund",    "current": 30000,  "target": 200000, "color": "#4ECDC4"},
]

CHART_THEME = dict(
    paper_bgcolor='rgba(0,0,0,0)',
    plot_bgcolor='rgba(0,0,0,0)',
    font=dict(color='#aaaaaa', family='DM Sans'),
    margin=dict(l=10, r=10, t=40, b=10),
    xaxis=dict(showgrid=False, color='#555', tickfont=dict(size=10)),
    yaxis=dict(showgrid=True, gridcolor='rgba(255,255,255,0.05)', color='#555', tickfont=dict(size=10)),
)

LEGEND_STYLE = dict(bgcolor='rgba(0,0,0,0)', font=dict(color='#aaa'))

# ─── Helper: Compute totals ──────────────────────────────────────────────────
def compute_totals(data):
    total_income   = sum(data['income'])
    total_expenses = sum(data['expenses'])
    balance        = total_income - total_expenses
    avg_risk       = round(np.mean(data['delinquency_risk']), 1)
    return total_income, total_expenses, balance, avg_risk

# ─── Landing Page ────────────────────────────────────────────────────────────
landing_page = html.Div(className="landing-page", children=[
    html.Div(className="landing-content", children=[
        html.Div("⚠", className="landing-icon"),
        html.H1("Pre-Delinquency Intervention", className="hero-title"),
        html.P("AI-Powered Financial Risk Monitoring & Early Warning System", className="hero-subtitle"),
        html.Button("Get Started →", id="go-bank-details", className="enter-btn")
    ])
])

# ─── Bank Details Page ───────────────────────────────────────────────────────
bank_details_page = html.Div(className="landing-page", children=[
    html.Div(className="landing-content", children=[
        html.H2("Bank Account Details", className="page-title"),
        html.Div(className="bank-details-card", children=[
            html.Div("Primary Bank Account", className="setting-label"),
            html.Div("HDFC Bank ****1234", className="setting-value"),
            html.Div("Account Type: Salary Account", className="bank-detail-line"),
            html.Div("IFSC: HDFC0001234",            className="bank-detail-line"),
            html.Div("Linked Mobile: +91-98xxxxxx21", className="bank-detail-line"),
        ]),
        html.Button("Continue to Dashboard →", id="enter-dashboard", className="enter-btn")
    ])
])

# ─── Dashboard Shell ─────────────────────────────────────────────────────────
dashboard_layout = html.Div(className="dashboard-container", children=[
    # Sidebar
    html.Div(className="sidebar", children=[
        html.Div(className="sidebar-brand", children=[
            html.Span("⚡", className="brand-icon"),
            html.Span("RiskGuard", className="brand-name"),
        ]),
        html.Div(className="sidebar-nav", children=[
            html.A([html.Span("🏠"), html.Span("Home")],        href="/home",     className="sidebar-item", id="nav-home"),
            html.A([html.Span("💰"), html.Span("Finance")],     href="/finance",  className="sidebar-item", id="nav-finance"),
            html.A([html.Span("📊"), html.Span("Analytics")],   href="/analytics",className="sidebar-item", id="nav-analytics"),
            html.A([html.Span("⚙️"), html.Span("Settings")],    href="/settings", className="sidebar-item", id="nav-settings"),
        ]),
        html.Div(className="sidebar-footer-section", children=[
            html.Div(className="sidebar-user", children=[
                html.Div("RK", className="user-avatar"),
                html.Div(className="user-info", children=[
                    html.Div("Rahul Kumar",       className="user-name"),
                    html.Div("HDFC ****1234",     className="user-bank"),
                ])
            ])
        ])
    ]),

    # Main area
    html.Div(className="main-content", children=[
        dcc.Location(id="content-url", refresh=False),
        # Topbar
        html.Div(className="topbar", children=[
            html.Div(id="topbar-title", className="topbar-title"),
            html.Div(className="topbar-right", children=[
                html.Div(className="search-bar", children=[
                    html.Span("🔍", className="search-icon"),
                    dcc.Input(placeholder="Search transactions...", className="search-input", type="text"),
                ]),
                html.Div("🔔", className="notif-btn"),
                html.Div("RK", className="topbar-avatar"),
            ])
        ]),
        html.Div(id="page-content", className="page-wrapper")
    ])
])

# ─── Home / Dashboard Page ───────────────────────────────────────────────────
def make_home_page(data=None):
    if data is None:
        data = DEFAULT_DATA
    total_income, total_expenses, balance, avg_risk = compute_totals(data)

    risk_color = "#FF6B6B" if avg_risk > 15 else "#FFD23F" if avg_risk > 8 else "#00D4AA"
    risk_label = "🔴 High" if avg_risk > 15 else "🟡 Medium" if avg_risk > 8 else "🟢 Low"

    # Mini sparkline for balance trend
    net_daily = [i - e for i, e in zip(data['income'], data['expenses'])]

    sparkline = go.Figure()
    sparkline.add_trace(go.Scatter(
        x=list(range(len(net_daily))),
        y=net_daily,
        fill='tozeroy',
        fillcolor='rgba(0,212,170,0.12)',
        line=dict(color='#00D4AA', width=2),
        mode='lines'
    ))
    sparkline.update_layout(
        height=80,
        margin=dict(l=0, r=0, t=0, b=0),
        paper_bgcolor='rgba(0,0,0,0)',
        plot_bgcolor='rgba(0,0,0,0)',
        xaxis=dict(visible=False),
        yaxis=dict(visible=False),
        showlegend=False,
    )

    return html.Div(className="page-content", children=[
        # ── Stat Cards Row ──────────────────────────────────────────────────
        html.Div(className="stats-row", children=[
            html.Div(className="stat-card", children=[
                html.Div(className="stat-card-header", children=[
                    html.Div(className="stat-icon teal", children="💳"),
                    html.Span("...", className="stat-dots"),
                ]),
                html.Div("Balance",              className="stat-label"),
                html.Div(f"₹{balance:,.0f}",    className="stat-value"),
                html.Div(className="stat-footer", children=[
                    html.Span("↑ 4.2%", className="stat-change positive"),
                    html.Span(" this month",  className="stat-period"),
                ]),
            ]),
            html.Div(className="stat-card", children=[
                html.Div(className="stat-card-header", children=[
                    html.Div(className="stat-icon green", children="💰"),
                    html.Span("...", className="stat-dots"),
                ]),
                html.Div("Total Income",            className="stat-label"),
                html.Div(f"₹{total_income:,.0f}",  className="stat-value"),
                html.Div(className="stat-footer", children=[
                    html.Span("↑ 6.25%", className="stat-change positive"),
                    html.Span(" vs last month",     className="stat-period"),
                ]),
            ]),
            html.Div(className="stat-card warning", children=[
                html.Div(className="stat-card-header", children=[
                    html.Div(className="stat-icon yellow", children="📊"),
                    html.Span("...", className="stat-dots"),
                ]),
                html.Div("Total Expenses",           className="stat-label"),
                html.Div(f"₹{total_expenses:,.0f}", className="stat-value teal"),
                html.Div(className="stat-footer", children=[
                    html.Span("↓ 3.0%", className="stat-change negative"),
                    html.Span(" vs last month",      className="stat-period"),
                ]),
            ]),
            html.Div(className=f"stat-card {'alert' if avg_risk > 15 else ''}", children=[
                html.Div(className="stat-card-header", children=[
                    html.Div(className="stat-icon red", children="⚠️"),
                    html.Span("...", className="stat-dots"),
                ]),
                html.Div("Avg Risk Score",        className="stat-label"),
                html.Div(f"{avg_risk}",           className="stat-value", style={"color": risk_color}),
                html.Div(className="stat-footer", children=[
                    html.Span(risk_label, className="stat-change"),
                ]),
            ]),
        ]),

        # ── Middle Row: Money Flow + Card ──────────────────────────────────
        html.Div(className="middle-row", children=[
            html.Div(className="card chart-card", children=[
                html.Div(className="card-header", children=[
                    html.Span("Money Flow", className="card-title"),
                    html.Div(className="chart-filters", children=[
                        html.Button("7D",  id="filter-7d",  className="filter-btn active", n_clicks=0),
                        html.Button("30D", id="filter-30d", className="filter-btn",        n_clicks=0),
                    ]),
                ]),
                dcc.Graph(id="money-flow-chart", config={"displayModeBar": False}, style={"height": "220px"}),
            ]),

            html.Div(className="card-column", children=[
                # Credit card widget
                html.Div(className="credit-card-widget", children=[
                    html.Div(className="cc-top", children=[
                        html.Span("⚡ RiskGuard", className="cc-brand"),
                        html.Span("HDFC", className="cc-bank"),
                    ]),
                    html.Div("Rahul Kumar",   className="cc-name"),
                    html.Div("3417 **** **** 1234", className="cc-number"),
                    html.Div(className="cc-bottom", children=[
                        html.Div(className="cc-meta", children=[
                            html.Div("Your Balance",    className="cc-meta-label"),
                            html.Div(f"₹{balance:,.0f}", className="cc-meta-value"),
                        ]),
                        html.Div(className="cc-meta", children=[
                            html.Div("Status",  className="cc-meta-label"),
                            html.Div("Active",  className="cc-meta-value"),
                        ]),
                        html.Div(className="cc-meta", children=[
                            html.Div("Exp",    className="cc-meta-label"),
                            html.Div("12/28",  className="cc-meta-value"),
                        ]),
                    ]),
                ]),

                # Risk alert box
                html.Div(className="risk-alert-card", children=[
                    html.Div("🚨 Risk Alert", className="risk-alert-title"),
                    html.Div(f"Avg delinquency risk: {avg_risk}/100", className="risk-alert-body"),
                    html.Div(
                        "Intervention recommended!" if avg_risk > 15 else "Monitor closely" if avg_risk > 8 else "Status: Healthy",
                        className="risk-alert-status",
                        style={"color": risk_color}
                    ),
                ]),
            ]),
        ]),

        # ── Bottom Row: Transactions + Planning ───────────────────────────
        html.Div(className="bottom-row", children=[
            html.Div(className="card", children=[
                html.Div(className="card-header", children=[
                    html.Span("Transactions", className="card-title"),
                    html.A("View All →", href="/finance", className="card-link"),
                ]),
                html.Div(className="transaction-list", children=[
                    html.Div(className=f"txn-item {'credit' if t['type']=='credit' else 'debit'}", children=[
                        html.Div(t["icon"],     className="txn-icon"),
                        html.Div(className="txn-info", children=[
                            html.Div(t["name"],  className="txn-name"),
                            html.Div(t["date"],  className="txn-date"),
                        ]),
                        html.Div(t["amount"],    className="txn-amount"),
                    ]) for t in TRANSACTIONS
                ]),
            ]),

            html.Div(className="card", children=[
                html.Div(className="card-header", children=[
                    html.Span("Planning Goals", className="card-title"),
                    html.Button("+ Add New", className="card-link btn-link"),
                ]),
                html.Div(className="planning-list", children=[
                    html.Div(className="goal-item", children=[
                        html.Div(className="goal-header", children=[
                            html.Span(g["name"], className="goal-name"),
                            html.Span(f"₹{g['current']:,} / ₹{g['target']:,}", className="goal-amounts"),
                        ]),
                        html.Div(className="goal-bar-bg", children=[
                            html.Div(className="goal-bar-fill",
                                     style={"width": f"{min(100, g['current']/g['target']*100):.0f}%",
                                            "background": g["color"]}),
                        ]),
                    ]) for g in PLANNING_GOALS
                ]),
            ]),
        ]),
    ])

# ─── Finance Page ─────────────────────────────────────────────────────────────
def make_finance_page():
    return html.Div(className="page-content", children=[
        html.Div(className="data-editor-banner", children=[
            html.Span("📝 Customize Chart Data", className="editor-label"),
            html.Span("Edit values below and click Apply", className="editor-hint"),
        ]),

        # Data editor
        html.Div(className="data-editor card", children=[
            html.Div(className="editor-grid", children=[
                html.Div(className="editor-col", children=[
                    html.Label("Monthly Income (₹)", className="editor-field-label"),
                    dcc.Textarea(
                        id="input-income",
                        value=",".join(map(str, [x for x in DEFAULT_DATA['income'] if x > 0][:6])),
                        className="editor-textarea",
                        placeholder="e.g. 50000,52000,48000,...",
                    ),
                ]),
                html.Div(className="editor-col", children=[
                    html.Label("Monthly Expenses (₹)", className="editor-field-label"),
                    dcc.Textarea(
                        id="input-expenses",
                        value=",".join(map(str, DEFAULT_DATA['expenses'][:6])),
                        className="editor-textarea",
                        placeholder="e.g. 12000,15000,11000,...",
                    ),
                ]),
                html.Div(className="editor-col", children=[
                    html.Label("Delinquency Risk Score (0–100)", className="editor-field-label"),
                    dcc.Textarea(
                        id="input-risk",
                        value=",".join(map(str, DEFAULT_DATA['delinquency_risk'][:6])),
                        className="editor-textarea",
                        placeholder="e.g. 2,15,1,25,...",
                    ),
                ]),
            ]),
            html.Button("Apply Changes", id="apply-data-btn", className="apply-btn", n_clicks=0),
            html.Div(id="apply-feedback", className="apply-feedback"),
        ]),

        # Charts 2×2 grid
        html.Div(className="charts-grid", children=[
            html.Div(className="card chart-box", children=[
                html.Div("Income vs Expenses", className="chart-box-title"),
                dcc.Graph(id="finance-bar-chart", config={"displayModeBar": False}),
            ]),
            html.Div(className="card chart-box", children=[
                html.Div("Income vs Expenses (Totals)", className="chart-box-title"),
                dcc.Graph(id="finance-pie-chart", config={"displayModeBar": False}),
            ]),
            html.Div(className="card chart-box", children=[
                html.Div("Delinquency Risk Score", className="chart-box-title"),
                dcc.Graph(id="finance-risk-chart", config={"displayModeBar": False}),
            ]),
            html.Div(className="card chart-box", children=[
                html.Div("30-Day Income Trend", className="chart-box-title"),
                dcc.Graph(id="finance-trend-chart", config={"displayModeBar": False}),
            ]),
        ]),

        # Prediction banner
        html.Div(className="prediction-banner", children=[
            html.Span("🤖 AI Prediction: ", className="pred-label"),
            html.Span(id="prediction-text"),
        ]),
    ])

# ─── Analytics Page ──────────────────────────────────────────────────────────
analytics_page = html.Div(className="page-content", children=[
    html.Div(className="charts-grid", children=[
        html.Div(className="card chart-box wide", children=[
            html.Div("Savings Growth Over 30 Days", className="chart-box-title"),
            dcc.Graph(id="analytics-savings-chart", config={"displayModeBar": False}),
        ]),
        html.Div(className="card chart-box", children=[
            html.Div("Risk Distribution", className="chart-box-title"),
            dcc.Graph(id="analytics-risk-dist", config={"displayModeBar": False}),
        ]),
    ]),
])

# ─── Settings Page ───────────────────────────────────────────────────────────
settings_page = html.Div(className="page-content", children=[
    html.H2("Settings", className="page-title"),
    html.Div(className="card settings-card", children=[
        html.Label("Bank Account",   className="setting-label"),
        html.Div("HDFC Bank ****1234", className="setting-value"),
        html.Label("Notification Preferences", className="setting-label"),
        html.Div([
            html.Div(["📧 Email", html.Span("ON",  className="toggle-on")],  className="toggle-item"),
            html.Div(["📱 SMS",   html.Span("OFF", className="toggle-off")], className="toggle-item"),
        ], className="toggle-group"),
    ])
])

# ─── App Layout ──────────────────────────────────────────────────────────────
app.layout = html.Div([
    dcc.Location(id="root-url",    refresh=False),
    dcc.Store(id="finance-store",  data=DEFAULT_DATA),
    html.Div(id="root-page"),
])

# ─── Root navigation ─────────────────────────────────────────────────────────
@app.callback(Output("root-page", "children"), Input("root-url", "pathname"))
def root_navigation(pathname):
    if pathname in ["/dashboard", "/home", "/finance", "/analytics", "/settings"]:
        return dashboard_layout
    elif pathname == "/bank-details":
        return bank_details_page
    return landing_page

@app.callback(Output("root-url", "pathname", allow_duplicate=True),
              Input("go-bank-details", "n_clicks"), prevent_initial_call=True)
def go_to_bank_details(n):
    if not n: raise PreventUpdate
    return "/bank-details"

@app.callback(Output("root-url", "pathname", allow_duplicate=True),
              Input("enter-dashboard", "n_clicks"), prevent_initial_call=True)
def enter_dashboard(n):
    if not n: raise PreventUpdate
    return "/home"

# ─── Content navigation ───────────────────────────────────────────────────────
@app.callback(
    [Output("page-content",  "children"),
     Output("topbar-title",  "children")],
    [Input("content-url",    "pathname"),
     Input("finance-store",  "data")]
)
def content_navigation(pathname, store_data):
    data = store_data if store_data else DEFAULT_DATA
    titles = {"/home": "Dashboard", "/finance": "Finance Analytics",
              "/analytics": "Advanced Analytics", "/settings": "Settings"}
    title = titles.get(pathname, "Dashboard")

    if pathname == "/finance":
        return make_finance_page(), title
    elif pathname == "/analytics":
        return analytics_page, title
    elif pathname == "/settings":
        return settings_page, title
    return make_home_page(data), title

# ─── Sidebar active highlight ────────────────────────────────────────────────
@app.callback(
    [Output("nav-home",      "className"),
     Output("nav-finance",   "className"),
     Output("nav-analytics", "className"),
     Output("nav-settings",  "className")],
    Input("content-url", "pathname")
)
def update_nav_active(pathname):
    base = "sidebar-item"
    routes = ["/home", "/finance", "/analytics", "/settings"]
    # Default to home when on /dashboard or /
    active_path = pathname if pathname in routes else "/home"
    return [f"{base} active" if r == active_path else base for r in routes]

# ─── Money-flow chart (home) ──────────────────────────────────────────────────
@app.callback(
    Output("money-flow-chart", "figure"),
    [Input("content-url", "pathname"),
     Input("filter-7d",   "n_clicks"),
     Input("filter-30d",  "n_clicks"),
     Input("finance-store","data")]
)
def update_money_flow(pathname, n7, n30, store_data):
    if pathname not in ["/home", "/dashboard", None, "/"]:
        raise PreventUpdate

    data = store_data if store_data else DEFAULT_DATA
    ctx  = callback_context
    days = 7 if ctx.triggered and "filter-7d" in ctx.triggered[0]["prop_id"] else 30

    dates    = data['dates'][-days:]
    income   = data['income'][-days:]
    expenses = data['expenses'][-days:]

    fig = go.Figure()
    fig.add_trace(go.Scatter(
        x=dates, y=income,
        fill='tozeroy', fillcolor='rgba(0,212,170,0.10)',
        line=dict(color='#00D4AA', width=2.5), name='Income',
        mode='lines', hovertemplate='₹%{y:,.0f}<extra>Income</extra>'
    ))
    fig.add_trace(go.Scatter(
        x=dates, y=expenses,
        fill='tozeroy', fillcolor='rgba(255,107,107,0.08)',
        line=dict(color='#FF6B6B', width=2, dash='dot'), name='Expenses',
        mode='lines', hovertemplate='₹%{y:,.0f}<extra>Expenses</extra>'
    ))
    fig.update_layout(**CHART_THEME, height=200, showlegend=True,
                      legend=dict(bgcolor='rgba(0,0,0,0)', font=dict(color='#aaa'), orientation='h', y=1.15, x=0))
    return fig

# ─── Finance charts ────────────────────────────────────────────────────────────
@app.callback(
    [Output("finance-bar-chart",   "figure"),
     Output("finance-pie-chart",   "figure"),
     Output("finance-risk-chart",  "figure"),
     Output("finance-trend-chart", "figure"),
     Output("prediction-text",     "children"),
     Output("apply-feedback",      "children")],
    [Input("apply-data-btn",  "n_clicks"),
     Input("content-url",     "pathname")],
    [State("input-income",   "value"),
     State("input-expenses", "value"),
     State("input-risk",     "value"),
     State("finance-store",  "data")]
)
def update_finance_charts(n_clicks, pathname, inc_str, exp_str, risk_str, store_data):
    if pathname != "/finance":
        raise PreventUpdate

    ctx = callback_context
    feedback = ""

    try:
        if ctx.triggered and "apply-data-btn" in ctx.triggered[0]["prop_id"] and n_clicks:
            income   = [float(x.strip()) for x in inc_str.split(",")   if x.strip()]
            expenses = [float(x.strip()) for x in exp_str.split(",")   if x.strip()]
            risk     = [float(x.strip()) for x in risk_str.split(",")  if x.strip()]
            n = min(len(income), len(expenses), len(risk))
            if n < 2:
                raise ValueError("Need at least 2 values per field")
            income, expenses, risk = income[:n], expenses[:n], risk[:n]
            dates = [f"P{i+1}" for i in range(n)]
            feedback = "✅ Data applied successfully!"
        else:
            data     = store_data if store_data else DEFAULT_DATA
            income   = data['income']
            expenses = data['expenses']
            risk     = data['delinquency_risk']
            dates    = data['dates']
    except Exception as e:
        data     = store_data if store_data else DEFAULT_DATA
        income   = data['income']
        expenses = data['expenses']
        risk     = data['delinquency_risk']
        dates    = data['dates']
        feedback = f"⚠️ Error: {e} — using previous data."

    total_inc = sum(income)
    total_exp = sum(expenses)
    avg_risk  = np.mean(risk)

    # Bar chart
    bar_fig = go.Figure()
    bar_fig.add_trace(go.Bar(x=dates, y=income,   name="Income",   marker_color="#00D4AA",
                             marker_line_width=0, hovertemplate='₹%{y:,.0f}<extra>Income</extra>'))
    bar_fig.add_trace(go.Bar(x=dates, y=expenses, name="Expenses", marker_color="#FF6B6B",
                             marker_line_width=0, hovertemplate='₹%{y:,.0f}<extra>Expenses</extra>'))
    bar_fig.update_layout(**CHART_THEME, barmode='group', height=260, showlegend=True,
                          legend=dict(bgcolor='rgba(0,0,0,0)', font=dict(color='#aaa')))

    # Pie chart
    pie_fig = go.Figure(data=[go.Pie(
        labels=["Income", "Expenses"],
        values=[total_inc, total_exp],
        hole=0.55,
        marker=dict(colors=["#00D4AA", "#FF6B6B"],
                    line=dict(color='#111', width=2)),
        textfont=dict(color='#ccc'),
        hovertemplate='%{label}: ₹%{value:,.0f}<extra></extra>'
    )])
    pie_fig.update_layout(
        paper_bgcolor='rgba(0,0,0,0)',
        plot_bgcolor='rgba(0,0,0,0)',
        height=260,
        font=dict(color='#aaa', family='DM Sans'),
        margin=dict(l=10, r=10, t=10, b=10),
        legend=dict(bgcolor='rgba(0,0,0,0)', orientation='v', x=1, y=0.5),
        annotations=[dict(text=f"₹{(total_inc-total_exp)/1000:.0f}K<br>Net",
                          x=0.5, y=0.5, font_size=13, showarrow=False,
                          font=dict(color='#00D4AA'))]
    )

    # Risk chart
    colors = ["#FF6B6B" if r > 20 else "#FFD23F" if r > 10 else "#00D4AA" for r in risk]
    risk_fig = go.Figure(data=[go.Bar(
        x=dates, y=risk, marker_color=colors, marker_line_width=0,
        hovertemplate='Risk: %{y}<extra></extra>'
    )])
    risk_fig.update_layout(**CHART_THEME, height=260)

    # Trend chart
    trend_fig = go.Figure()
    trend_fig.add_trace(go.Scatter(
        x=dates, y=income,
        mode='lines+markers',
        line=dict(color='#00D4AA', width=2.5),
        marker=dict(size=5, color='#00D4AA'),
        fill='tozeroy', fillcolor='rgba(0,212,170,0.08)',
        name='Income', hovertemplate='₹%{y:,.0f}<extra></extra>'
    ))
    trend_fig.add_trace(go.Scatter(
        x=dates, y=expenses,
        mode='lines',
        line=dict(color='#FF6B6B', width=1.5, dash='dot'),
        name='Expenses', hovertemplate='₹%{y:,.0f}<extra></extra>'
    ))
    trend_fig.update_layout(**CHART_THEME, height=260)

    # Prediction
    prob = min(99, round(avg_risk * 2.5 + (max(0, total_exp - total_inc) / max(1, total_inc)) * 40))
    pred_color  = "#FF6B6B" if prob > 60 else "#FFD23F" if prob > 30 else "#00D4AA"
    pred_text   = (f"Based on current data, there is a "
                   f"{prob}% probability of delinquency within 30 days. "
                   f"{'Immediate intervention recommended!' if prob > 60 else 'Monitor closely and reduce discretionary spending.' if prob > 30 else 'Financial health looks stable. Keep it up!'}")

    return (bar_fig, pie_fig, risk_fig, trend_fig,
            html.Span(pred_text, style={"color": pred_color}),
            feedback)

# ─── Analytics charts ─────────────────────────────────────────────────────────
@app.callback(
    [Output("analytics-savings-chart", "figure"),
     Output("analytics-risk-dist",     "figure")],
    [Input("content-url", "pathname"),
     Input("finance-store","data")]
)
def update_analytics(pathname, store_data):
    if pathname != "/analytics":
        raise PreventUpdate
    data   = store_data if store_data else DEFAULT_DATA
    dates  = data['dates']
    risk   = data['delinquency_risk']
    income = data['income']
    expenses = data['expenses']
    savings = [max(0, i - e) for i, e in zip(income, expenses)]

    sav_fig = go.Figure()
    sav_fig.add_trace(go.Scatter(
        x=dates, y=savings, mode='lines+markers',
        line=dict(color='#4ECDC4', width=2.5),
        fill='tozeroy', fillcolor='rgba(78,205,196,0.10)',
        hovertemplate='₹%{y:,.0f}<extra>Savings</extra>'
    ))
    sav_fig.update_layout(**CHART_THEME, height=280)

    risk_dist = go.Figure(data=[go.Histogram(
        x=risk, nbinsx=10,
        marker_color='#FFD23F', marker_line_color='#111', marker_line_width=1,
        hovertemplate='Risk %{x}: %{y} days<extra></extra>'
    )])
    risk_dist.update_layout(**CHART_THEME, height=280, title="")

    return sav_fig, risk_dist

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8050)
