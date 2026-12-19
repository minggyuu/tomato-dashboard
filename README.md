[tomato_rf_marimo-v2.py](https://github.com/user-attachments/files/36580843/tomato_rf_marimo-v2.py)
# tomato-dashboardimport marimo

__generated_with = "0.10.0"
app = marimo.App(
    width="full",
    app_title="토마토 수확량 예측 대시보드 · 랜덤포레스트",
)


@app.cell
def _():
    import marimo as mo
    return (mo,)


@app.cell
def _():
    CONDITIONS = [
        {
            "label": "전체 23개 시군 (290건)",
            "rf": {"r2": 0.2762, "mae": 2.2591, "rmse": 3.3825, "wape": 47.57},
            "et": {"r2": 0.3987, "mae": 2.2620, "rmse": 3.0830, "wape": 47.63},
        },
        {
            "label": "채택 기준 (283건)",
            "rf": {"r2": 0.3188, "mae": 2.1705, "rmse": 3.1698, "wape": 46.75},
            "et": {"r2": 0.4248, "mae": 2.1749, "rmse": 2.9129, "wape": 46.84},
        },
        {
            "label": "추가 정제 기준 (277건)",
            "rf": {"r2": 0.3097, "mae": 2.1128, "rmse": 3.0653, "wape": 46.56},
            "et": {"r2": 0.4041, "mae": 2.1370, "rmse": 2.8480, "wape": 47.10},
        },
    ]

    CSS = """
    <style>
      .tm-wrap {
        font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Malgun Gothic", "Noto Sans KR", sans-serif;
        color: #1f2a1f;
        line-height: 1.55;
        max-width: 1120px;
        margin: 0 auto;
      }
      .tm-header {
        background: linear-gradient(135deg, #215239 0%, #2f6f4e 65%, #3d855f 100%);
        color: #fff;
        padding: 28px 32px;
        border-radius: 18px;
        box-shadow: 0 4px 18px rgba(31, 42, 31, 0.08);
        margin-bottom: 18px;
        display: flex;
        flex-wrap: wrap;
        justify-content: space-between;
        align-items: center;
        gap: 16px;
      }
      .tm-badge {
        display: inline-block;
        background: rgba(255,255,255,0.18);
        border: 1px solid rgba(255,255,255,0.28);
        padding: 4px 12px;
        border-radius: 999px;
        font-size: 12px;
        font-weight: 600;
        margin-bottom: 10px;
      }
      .tm-header h1 {
        font-size: 24px;
        font-weight: 700;
        margin: 0 0 6px 0;
        letter-spacing: -0.3px;
        color: #fff;
      }
      .tm-header p {
        font-size: 14px;
        color: rgba(255,255,255,0.9);
        margin: 0;
      }
      .tm-meta {
        background: rgba(255,255,255,0.13);
        border: 1px solid rgba(255,255,255,0.2);
        border-radius: 12px;
        padding: 12px 16px;
        font-size: 13px;
        min-width: 220px;
      }
      .tm-meta div {
        display: flex;
        justify-content: space-between;
        gap: 12px;
        margin-bottom: 4px;
      }
      .tm-meta div:last-child { margin-bottom: 0; }
      .tm-meta span { color: rgba(255,255,255,0.82); }

      .tm-kpi-grid {
        display: grid;
        grid-template-columns: repeat(4, 1fr);
        gap: 14px;
        margin-bottom: 18px;
      }
      .tm-card {
        background: #ffffff;
        border: 1px solid #dce2d8;
        border-radius: 14px;
        padding: 20px;
        box-shadow: 0 4px 18px rgba(31, 42, 31, 0.05);
      }
      .tm-kpi-label {
        font-size: 13px;
        font-weight: 600;
        color: #5a6859;
        margin-bottom: 8px;
        display: flex;
        justify-content: space-between;
        align-items: center;
      }
      .tm-kpi-value {
        font-size: 29px;
        font-weight: 800;
        color: #1f2a1f;
        letter-spacing: -0.6px;
        margin-bottom: 8px;
      }
      .tm-pill {
        display: inline-block;
        padding: 3px 8px;
        border-radius: 999px;
        font-size: 12px;
        font-weight: 600;
        background: #e7f4ec;
        color: #257a4f;
        margin-bottom: 8px;
      }
      .tm-kpi-desc {
        font-size: 12.5px;
        color: #5a6859;
        line-height: 1.45;
      }
      .tm-two-col {
        display: grid;
        grid-template-columns: 1.25fr 1fr;
        gap: 16px;
        margin-bottom: 16px;
      }
      .tm-sec-title {
        font-size: 16px;
        font-weight: 700;
        margin-bottom: 4px;
        color: #1f2a1f;
      }
      .tm-sec-sub {
        font-size: 13px;
        color: #5a6859;
        margin-bottom: 14px;
      }
      .tm-callout {
        border-radius: 12px;
        padding: 13px 15px;
        margin-bottom: 10px;
        font-size: 13.5px;
      }
      .tm-callout:last-child { margin-bottom: 0; }
      .tm-callout.good { background: #e7f4ec; border-left: 4px solid #257a4f; }
      .tm-callout.warn { background: #fef4e6; border-left: 4px solid #a96314; }
      .tm-callout.soft { background: #eef2eb; border-left: 4px solid #2f6f4e; }
      .tm-callout strong { display: block; margin-bottom: 4px; color: #1f2a1f; }

      .tm-legend {
        display: flex;
        gap: 16px;
        font-size: 12.5px;
        color: #5a6859;
        margin-bottom: 10px;
      }
      .tm-legend-item { display: flex; align-items: center; gap: 6px; }
      .tm-swatch { width: 12px; height: 12px; border-radius: 3px; display: inline-block; }

      .tm-table-wrap { overflow-x: auto; }
      .tm-table {
        width: 100%;
        border-collapse: collapse;
        font-size: 13.5px;
      }
      .tm-table th, .tm-table td {
        padding: 11px 12px;
        border-bottom: 1px solid #dce2d8;
        text-align: center;
        white-space: nowrap;
      }
      .tm-table th {
        background: #eef2eb;
        color: #1f2a1f;
        font-weight: 700;
      }
      .tm-table td:first-child, .tm-table th:first-child { text-align: left; }
      .tm-table tr.tm-highlight td {
        background: #f0f7f3;
        font-weight: 700;
      }
      .tm-badge-rf {
        display: inline-block;
        padding: 2px 8px;
        border-radius: 6px;
        background: #e3f0e9;
        color: #215239;
        font-size: 12px;
        font-weight: 700;
      }
      .tm-badge-et {
        display: inline-block;
        padding: 2px 8px;
        border-radius: 6px;
        background: #edf0f3;
        color: #465768;
        font-size: 12px;
        font-weight: 700;
      }
      .tm-win { color: #257a4f; font-weight: 700; font-size: 12px; margin-left: 4px; }

      .tm-notice {
        background: #fdf1ec;
        border: 1px solid #f0c9ba;
        border-radius: 14px;
        padding: 16px 20px;
        margin-top: 18px;
        font-size: 13.5px;
        max-width: 1120px;
        margin-left: auto;
        margin-right: auto;
      }
      .tm-notice h3 {
        font-size: 14.5px;
        color: #8f3b1e;
        margin: 0 0 6px 0;
      }
      .tm-notice ul { padding-left: 18px; margin: 0; color: #5b3b2e; }
      .tm-notice li { margin-bottom: 4px; }

      .tm-footer {
        text-align: center;
        font-size: 12px;
        color: #5a6859;
        margin-top: 18px;
      }
      @media (max-width: 900px) {
        .tm-kpi-grid { grid-template-columns: repeat(2, 1fr); }
        .tm-two-col { grid-template-columns: 1fr; }
      }
      @media (max-width: 520px) {
        .tm-kpi-grid { grid-template-columns: 1fr; }
        .tm-header { padding: 20px; }
      }
    </style>
    """
    return CONDITIONS, CSS


@app.cell
def _(CSS, mo):
    header = mo.Html(
        CSS
        + """
        <div class="tm-wrap">
          <div class="tm-header">
            <div>
              <div class="tm-badge">과제 기준 모델 · 랜덤포레스트 (283건)</div>
              <h1>토마토 수확량 예측 대시보드</h1>
              <p>농장주가 바로 이해하고 활용할 수 있는 <strong>랜덤포레스트(Random Forest)</strong> 성능 요약 및 모델 비교</p>
            </div>
            <div class="tm-meta">
              <div><span>선택 모델</span><strong>랜덤포레스트 (RF)</strong></div>
              <div><span>평가 기준</span><strong>채택 데이터 기준</strong></div>
              <div><span>검증 건수</span><strong>283건 (전체 290건)</strong></div>
            </div>
          </div>
        </div>
        """
    )
    header
    return (header,)


@app.cell
def _(mo):
    metric_selector = mo.ui.radio(
        options={
            "R² (설명력 · 높을수록 좋음)": "r2",
            "MAE (평균 절대오차 · 낮을수록 좋음)": "mae",
            "RMSE (큰 오차 · 낮을수록 좋음)": "rmse",
            "WAPE (오차율 % · 낮을수록 좋음)": "wape",
        },
        value="R² (설명력 · 높을수록 좋음)",
        inline=True,
        label="비교 지표 선택:",
    )
    return (metric_selector,)


@app.cell
def _(CONDITIONS, CSS, metric_selector, mo):
    # Farmer View SVG
    farmer_items = [
        ("R² (설명력 ↑)", 0.2762, 0.3188, 0.45, lambda v: f"{v:.4f}", "+15.4%"),
        ("MAE (오차 ↓)", 2.2591, 2.1705, 2.60, lambda v: f"{v:.4f}", "-3.92%"),
        ("RMSE (큰 오차 ↓)", 3.3825, 3.1698, 3.80, lambda v: f"{v:.4f}", "-6.29%"),
        ("WAPE (오차율 ↓)", 47.57, 46.75, 55.0, lambda v: f"{v:.2f}%", "-0.82%p"),
    ]
    left, bar_max_w, row_h, start_y = 135, 315, 56, 22
    f_svg_parts = []
    for i, (name, full_v, sel_v, mx, fmt, note) in enumerate(farmer_items):
        y = start_y + i * row_h
        w_full = (full_v / mx) * bar_max_w
        w_sel = (sel_v / mx) * bar_max_w
        f_svg_parts.append(
            f'<text x="4" y="{y + 21}" font-size="13" font-weight="600" fill="#1f2a1f">{name}</text>'
            f'<rect x="{left}" y="{y + 4}" width="{w_full:.1f}" height="14" rx="4" fill="#b8c4b8" />'
            f'<text x="{left + w_full + 6:.1f}" y="{y + 15}" font-size="11.5" fill="#5a6859">{fmt(full_v)}</text>'
            f'<rect x="{left}" y="{y + 22}" width="{w_sel:.1f}" height="14" rx="4" fill="#2f6f4e" />'
            f'<text x="{left + w_sel + 6:.1f}" y="{y + 33}" font-size="11.5" font-weight="700" fill="#215239">{fmt(sel_v)} ({note})</text>'
        )
    farmer_svg = (
        '<svg viewBox="0 0 560 250" style="width:100%;height:auto;display:block;">'
        + "".join(f_svg_parts)
        + "</svg>"
    )

    farmer_tab = mo.Html(
        CSS
        + f"""
        <div class="tm-wrap">
          <div class="tm-kpi-grid">
            <div class="tm-card">
              <div class="tm-kpi-label"><span>설명력 (R²)</span><span>높을수록 좋음</span></div>
              <div class="tm-kpi-value">0.3188</div>
              <div class="tm-pill">전체 대비 +0.0426 (+15.4%)</div>
              <div class="tm-kpi-desc">실제 수확량 변동의 약 <strong>31.9%</strong>를 모델이 설명합니다. 채택 기준 적용 후 예측 안정성이 올라갔습니다.</div>
            </div>
            <div class="tm-card">
              <div class="tm-kpi-label"><span>평균 절대오차 (MAE)</span><span>낮을수록 좋음</span></div>
              <div class="tm-kpi-value">2.1705</div>
              <div class="tm-pill">전체 대비 -0.0886 (-3.92%)</div>
              <div class="tm-kpi-desc">예측값과 실제값의 평균 차이입니다. <strong>같은 조건의 엑스트라트리(2.1749)보다 미세하게 더 작습니다.</strong></div>
            </div>
            <div class="tm-card">
              <div class="tm-kpi-label"><span>큰 오차 민감도 (RMSE)</span><span>낮을수록 좋음</span></div>
              <div class="tm-kpi-value">3.1698</div>
              <div class="tm-pill">전체 대비 -0.2127 (-6.29%)</div>
              <div class="tm-kpi-desc">예측이 크게 빗나간 사례의 비중을 보여줍니다. 채택 기준 적용 후 큰 오차가 눈에 띄게 줄었습니다.</div>
            </div>
            <div class="tm-card">
              <div class="tm-kpi-label"><span>전체 오차율 (WAPE)</span><span>낮을수록 좋음</span></div>
              <div class="tm-kpi-value">46.75%</div>
              <div class="tm-pill">전체 대비 -0.82%p</div>
              <div class="tm-kpi-desc">전체 실제 물량 대비 절대오차 비율입니다. 단독 결정이 아닌 <strong>출하·자재 계획의 참고 기준</strong>으로 적합합니다.</div>
            </div>
          </div>

          <div class="tm-two-col">
            <div class="tm-card">
              <div class="tm-sec-title">전체 데이터 대비 무엇이 좋아졌나요?</div>
              <div class="tm-sec-sub">랜덤포레스트 모델 기준: 전체 23개 시군(290건) vs 채택 기준(283건)</div>
              <div class="tm-legend">
                <div class="tm-legend-item"><span class="tm-swatch" style="background:#b8c4b8;"></span>전체 23개 시군 (290건)</div>
                <div class="tm-legend-item"><span class="tm-swatch" style="background:#2f6f4e;"></span>채택 기준 (283건)</div>
              </div>
              {farmer_svg}
            </div>
            <div class="tm-card">
              <div class="tm-sec-title">농장주를 위한 한눈에 요약</div>
              <div class="tm-sec-sub">어려운 통계 용어를 현장 기준으로 바꿨습니다.</div>
              <div class="tm-callout good">
                <strong>1. 왜 채택 기준(283건)이 더 현실적인가요?</strong>
                전체 290건 대비 채택 기준(283건)에서 4개 지표(R², MAE, RMSE, WAPE)가 <strong>모두 동시에 개선</strong>되었습니다. 특히 크게 빗나가는 오차(RMSE)가 6.29% 줄어들어 일반 농가 기준의 예측 신뢰도가 높아졌습니다.
              </div>
              <div class="tm-callout soft">
                <strong>2. 왜 랜덤포레스트를 선택했나요?</strong>
                같은 조건(283건)에서 평균적인 빗나감(MAE 2.1705, WAPE 46.75%)은 랜덤포레스트가 엑스트라트리(MAE 2.1749, WAPE 46.84%)보다 조금 더 낮아 <strong>보통 상황의 오차를 줄이는 데 유리</strong>합니다.
              </div>
              <div class="tm-callout warn">
                <strong>3. 현장에서는 이렇게 쓰시면 됩니다</strong>
                WAPE가 46.75% 수준이므로 "예측 숫자를 그대로 믿고 계약"하기보다, <strong>전년 실적·현재 생육 상태와 함께 참고하는 보조 지표</strong>로 활용하는 것이 가장 안전합니다.
              </div>
            </div>
          </div>
        </div>
        """
    )

    # Compare View SVG
    metric = metric_selector.value
    meta = {
        "r2": {"max": 0.50, "fmt": lambda v: f"{v:.4f}"},
        "mae": {"max": 2.60, "fmt": lambda v: f"{v:.4f}"},
        "rmse": {"max": 3.80, "fmt": lambda v: f"{v:.4f}"},
        "wape": {"max": 55.0, "fmt": lambda v: f"{v:.2f}%"},
    }[metric]

    W, H, padL, padR, padT, padB = 820, 275, 62, 30, 30, 50
    chartW, chartH = W - padL - padR, H - padT - padB
    c_svg = []
    for t in range(5):
        val = (meta["max"] / 4) * t
        y = padT + chartH - (t / 4) * chartH
        lbl = f"{val:.0f}%" if metric == "wape" else f"{val:.2f}"
        c_svg.append(
            f'<line x1="{padL}" y1="{y:.1f}" x2="{W - padR}" y2="{y:.1f}" stroke="#e2e7df" stroke-width="1" />'
            f'<text x="{padL - 10}" y="{y + 4:.1f}" text-anchor="end" font-size="11.5" fill="#5a6859">{lbl}</text>'
        )

    groupW = chartW / len(CONDITIONS)
    barW, gap = 54, 14
    for i, c in enumerate(CONDITIONS):
        cx = padL + groupW * i + groupW / 2
        v_rf, v_et = c["rf"][metric], c["et"][metric]
        h_rf = (v_rf / meta["max"]) * chartH
        h_et = (v_et / meta["max"]) * chartH
        x_rf = cx - barW - gap / 2
        x_et = cx + gap / 2
        y_rf = padT + chartH - h_rf
        y_et = padT + chartH - h_et
        if i == 1:
            c_svg.append(
                f'<rect x="{cx - groupW/2 + 12:.1f}" y="{padT - 12}" width="{groupW - 24:.1f}" '
                f'height="{chartH + 22}" rx="10" fill="#f0f7f3" stroke="#cde3d6" stroke-dasharray="4 3" />'
            )
        weight = "700" if i == 1 else "600"
        tcolor = "#215239" if i == 1 else "#1f2a1f"
        c_svg.append(
            f'<rect x="{x_rf:.1f}" y="{y_rf:.1f}" width="{barW}" height="{h_rf:.1f}" rx="6" fill="#2f6f4e" />'
            f'<text x="{x_rf + barW/2:.1f}" y="{y_rf - 7:.1f}" text-anchor="middle" font-size="12" font-weight="700" fill="#215239">{meta["fmt"](v_rf)}</text>'
            f'<rect x="{x_et:.1f}" y="{y_et:.1f}" width="{barW}" height="{h_et:.1f}" rx="6" fill="#6b7d8f" />'
            f'<text x="{x_et + barW/2:.1f}" y="{y_et - 7:.1f}" text-anchor="middle" font-size="12" font-weight="600" fill="#465768">{meta["fmt"](v_et)}</text>'
            f'<text x="{cx:.1f}" y="{H - 20}" text-anchor="middle" font-size="13" font-weight="{weight}" fill="{tcolor}">{c["label"]}</text>'
        )

    compare_svg = (
        f'<svg viewBox="0 0 {W} {H}" style="width:100%;height:auto;display:block;">'
        + "".join(c_svg)
        + "</svg>"
    )

    compare_chart_card = mo.Html(
        CSS
        + f"""
        <div class="tm-wrap">
          <div class="tm-card" style="margin-bottom:16px;">
            <div class="tm-sec-title">조건별 모델 성능 시각화 (RF vs 통합 엑스트라트리)</div>
            <div class="tm-sec-sub">위 지표 선택 버튼으로 각 평가 조건(290건 · 283건 · 277건)에서의 차이를 비교하세요.</div>
            <div class="tm-legend">
              <div class="tm-legend-item"><span class="tm-swatch" style="background:#2f6f4e;"></span>랜덤포레스트 (RF)</div>
              <div class="tm-legend-item"><span class="tm-swatch" style="background:#6b7d8f;"></span>통합 엑스트라트리 (ET)</div>
            </div>
            {compare_svg}
          </div>
          <div class="tm-card">
            <div class="tm-sec-title">과제 검증 결과 요약표 (검증된 3개 조건)</div>
            <div class="tm-sec-sub">강조된 행이 현재 채택한 <strong>랜덤포레스트(283건)</strong> 조건입니다.</div>
            <div class="tm-table-wrap">
              <table class="tm-table">
                <thead>
                  <tr>
                    <th>평가 조건</th><th>건수</th><th>모델</th>
                    <th>R² (↑)</th><th>MAE (↓)</th><th>RMSE (↓)</th><th>WAPE (↓)</th>
                  </tr>
                </thead>
                <tbody>
                  <tr>
                    <td>전체 23개 시군</td><td>290건</td><td><span class="tm-badge-rf">랜덤포레스트</span></td>
                    <td>0.2762</td><td>2.2591<span class="tm-win">★</span></td><td>3.3825</td><td>47.57%<span class="tm-win">★</span></td>
                  </tr>
                  <tr>
                    <td>전체 23개 시군</td><td>290건</td><td><span class="tm-badge-et">통합 엑스트라트리</span></td>
                    <td>0.3987<span class="tm-win">★</span></td><td>2.2620</td><td>3.0830<span class="tm-win">★</span></td><td>47.63%</td>
                  </tr>
                  <tr class="tm-highlight">
                    <td>채택 기준</td><td>283건</td><td><span class="tm-badge-rf">랜덤포레스트</span></td>
                    <td>0.3188</td><td>2.1705<span class="tm-win">★</span></td><td>3.1698</td><td>46.75%<span class="tm-win">★</span></td>
                  </tr>
                  <tr>
                    <td>채택 기준</td><td>283건</td><td><span class="tm-badge-et">통합 엑스트라트리</span></td>
                    <td>0.4248<span class="tm-win">★</span></td><td>2.1749</td><td>2.9129<span class="tm-win">★</span></td><td>46.84%</td>
                  </tr>
                  <tr>
                    <td>추가 정제 기준</td><td>277건</td><td><span class="tm-badge-rf">랜덤포레스트</span></td>
                    <td>0.3097</td><td>2.1128<span class="tm-win">★</span></td><td>3.0653</td><td>46.56%<span class="tm-win">★</span></td>
                  </tr>
                  <tr>
                    <td>추가 정제 기준</td><td>277건</td><td><span class="tm-badge-et">통합 엑스트라트리</span></td>
                    <td>0.4041<span class="tm-win">★</span></td><td>2.1370</td><td>2.8480<span class="tm-win">★</span></td><td>47.10%</td>
                  </tr>
                </tbody>
              </table>
            </div>
            <p style="font-size:12.5px;color:#5a6859;margin-top:10px;">
              ★ 표시: 같은 평가 조건 내에서 두 모델 중 해당 지표가 더 우수한 값입니다.
            </p>
          </div>
        </div>
        """
    )

    compare_tab = mo.vstack([metric_selector, compare_chart_card], gap=0.75)

    guide_tab = mo.Html(
        CSS
        + """
        <div class="tm-wrap">
          <div class="tm-two-col">
            <div class="tm-card">
              <div class="tm-sec-title">지표 해석 가이드 (농장주 &amp; 발표용)</div>
              <div class="tm-sec-sub">발표나 보고서에서 그대로 인용할 수 있는 쉬운 설명입니다.</div>
              <div class="tm-callout soft">
                <strong>R² (결정계수 · 0.3188)</strong>
                모델이 수확량 변화의 약 31.9%를 설명합니다. 시설 환경·기상 외에 품종, 작업자 숙련도, 병해충 관리 등 기록되지 않은 변수가 존재하므로 0.3대 설명력은 추가 변수 확보 여지를 의미합니다.
              </div>
              <div class="tm-callout soft">
                <strong>MAE (평균 절대오차 · 2.1705)</strong>
                모든 예측값에서 실제값과의 차이를 단순 평균 낸 수치입니다. "평균적으로 얼마나 빗나가는가"를 직관적으로 보여주며, 3개 조건 모두에서 랜덤포레스트가 엑스트라트리보다 낮습니다.
              </div>
              <div class="tm-callout soft">
                <strong>RMSE (평균제곱근오차 · 3.1698)</strong>
                큰 오차에 더 큰 벌점을 주는 지표입니다. 전체 데이터(290건) 대비 채택 기준(283건)에서 3.3825 → 3.1698(-6.29%)로 크게 개선되어, 이상치 영향이 완화되었음을 보여줍니다.
              </div>
              <div class="tm-callout soft">
                <strong>WAPE (가중 절대 백분율 오차 · 46.75%)</strong>
                전체 실제 수확량 합계 대비 오차 총량의 비율입니다. 단위가 다른 농가·지역을 함께 비교할 때 유용합니다.
              </div>
            </div>
            <div class="tm-card">
              <div class="tm-sec-title">RF와 ET 중 무엇을 중심으로 설명할까요?</div>
              <div class="tm-sec-sub">과제 보고서 작성 시 균형 잡힌 결론 포인트</div>
              <div class="tm-callout good">
                <strong>랜덤포레스트(RF) 강점 — 평균적 안정성</strong>
                3개 조건 모두에서 <strong>MAE와 WAPE가 엑스트라트리보다 낮았습니다.</strong> 일상적인 예측 오차의 총량을 줄이는 데 유리합니다.
              </div>
              <div class="tm-callout warn">
                <strong>통합 엑스트라트리(ET) 강점 — 설명력과 극단 오차</strong>
                3개 조건 모두에서 <strong>R²가 더 높고 RMSE가 더 낮았습니다.</strong> (283건 기준 R² 0.4248 vs 0.3188, RMSE 2.9129 vs 3.1698). 크게 튀는 오차를 줄이는 데 강점이 있습니다.
              </div>
              <div class="tm-callout soft">
                <strong>추천 결론 문장</strong>
                "채택 기준(283건)에서 랜덤포레스트는 평균 오차(MAE 2.1705, WAPE 46.75%) 측면에서 가장 안정적이며, 큰 오차와 설명력은 통합 엑스트라트리가 우세합니다. 실무 적용 시에는 두 모델의 장단점을 비교해 목적에 맞게 선택하거나 앙상블 보완을 검토할 수 있습니다."
              </div>
            </div>
          </div>
        </div>
        """
    )

    tabs = mo.ui.tabs(
        {
            "🌱 농장주 요약 보기": farmer_tab,
            "📊 과제 제출용 성능 비교 (RF vs ET)": compare_tab,
            "🧭 현장 활용·해석 가이드": guide_tab,
        }
    )
    tabs
    return (tabs,)


@app.cell
def _(CSS, mo):
    notice = mo.Html(
        CSS
        + """
        <div class="tm-notice">
          <h3>📌 데이터 반영 범위 안내 (임의 수치 미포함)</h3>
          <ul>
            <li>이 마리모 대시보드는 확인된 <strong>3개 평가 조건(전체 290건, 채택 기준 283건, 추가 정제 기준 277건)의 검증된 지표</strong>만 반영했습니다.</li>
            <li>2018~2023년 학습 원본 데이터 및 2024년 입력 변수 파일(CSV/Excel)이 아직 첨부되지 않아, <strong>월별·시군별 개별 예측값 그래프, 변수 제거 효과(ablation) 표, 예측 CSV 다운로드</strong>는 임의의 숫자를 넣지 않았습니다.</li>
            <li>원본 데이터 파일을 올려주시면 이 마리모 노트북에 <strong>실제 랜덤포레스트 재학습 셀</strong>까지 바로 연결해 드리겠습니다.</li>
          </ul>
        </div>
        <div class="tm-footer">
          토마토 수확량 예측 대시보드 · 랜덤포레스트 (n=283) · Marimo App
        </div>
        """
    )
    notice
    return (notice,)


if __name__ == "__main__":
    app.run()
