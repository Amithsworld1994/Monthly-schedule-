# Monthly-schedule-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>January 2027 – S6 WP Timetable Calendar</title>
  <style>
    :root {
      --cal-red: #b71c1c;
      --cal-red-soft: #fdf2f2;
      --cal-border: #2c2c2c;
      --cal-grid: #8c8c8c;
      --cal-text: #1a1a1a;
      --cal-muted: #555555;
      --bg-page: #eceef1;
      --paper-bg: #ffffff;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Segoe UI", Arial, Helvetica, sans-serif;
      background-color: var(--bg-page);
      color: var(--cal-text);
      padding: 18px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .toolbar {
      width: 100%;
      max-width: 1120px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      gap: 10px;
      flex-wrap: wrap;
    }

    .toolbar-info {
      font-size: 13px;
      color: #444;
    }

    .toolbar-actions {
      display: flex;
      gap: 8px;
      align-items: center;
    }

    .btn-print,
    .btn-save {
      color: #fff;
      border: none;
      padding: 8px 18px;
      font-size: 13px;
      font-weight: 600;
      border-radius: 4px;
      cursor: pointer;
    }

    .btn-print {
      background-color: var(--cal-red);
    }

    .btn-print:hover {
      background-color: #8e1313;
    }

    .btn-save {
      background-color: #1b5e20;
    }

    .btn-save:hover {
      background-color: #144a18;
    }

    .save-status {
      font-size: 12px;
      color: #1b5e20;
      font-weight: 600;
      min-width: 120px;
    }

    .calendar-sheet {
      width: 100%;
      max-width: 1120px;
      background-color: var(--paper-bg);
      border: 3px solid var(--cal-red);
      outline: 1px solid #d9d9d9;
      padding: 14px 18px 16px;
      box-shadow: 0 6px 22px rgba(0, 0, 0, 0.12);
    }

    .cal-header {
      display: grid;
      grid-template-columns: 1fr auto 1fr;
      align-items: center;
      border-bottom: 2.5px solid var(--cal-red);
      padding-bottom: 8px;
      margin-bottom: 6px;
    }

    .header-left {
      font-size: 12px;
      line-height: 1.4;
      color: #333;
      font-weight: 600;
    }

    .header-center {
      text-align: center;
    }

    .year-month {
      display: flex;
      align-items: baseline;
      justify-content: center;
      gap: 12px;
    }

    .year-num {
      font-size: 38px;
      font-weight: 900;
      color: var(--cal-text);
      letter-spacing: 1px;
      line-height: 1;
    }

    .month-name-block {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
      line-height: 1.05;
    }

    .month-ml {
      font-size: 16px;
      font-weight: 800;
      color: var(--cal-red);
    }

    .month-en {
      font-size: 22px;
      font-weight: 900;
      color: var(--cal-text);
      letter-spacing: 0.8px;
    }

    .header-right {
      text-align: right;
      font-size: 12px;
      line-height: 1.4;
      color: #333;
      font-weight: 600;
    }

    .header-badge {
      display: inline-block;
      background-color: var(--cal-red);
      color: #fff;
      font-size: 11px;
      font-weight: 700;
      padding: 2px 8px;
      border-radius: 2px;
      margin-top: 2px;
    }

    table.cal-grid {
      width: 100%;
      border-collapse: collapse;
      table-layout: fixed;
      border: 2px solid var(--cal-border);
    }

    table.cal-grid thead th {
      border: 1.5px solid var(--cal-border);
      padding: 6px 4px;
      background-color: #f4f4f4;
      text-align: center;
      vertical-align: middle;
    }

    table.cal-grid thead th.sun-head {
      color: var(--cal-red);
      background-color: var(--cal-red-soft);
    }

    .day-ml {
      display: block;
      font-size: 13px;
      font-weight: 800;
      line-height: 1.2;
    }

    .day-en {
      display: block;
      font-size: 11px;
      font-weight: 800;
      letter-spacing: 0.6px;
      margin-top: 1px;
    }

    table.cal-grid tbody td {
      border: 1px solid var(--cal-grid);
      height: 86px;
      vertical-align: top;
      padding: 4px 6px;
      background-color: #ffffff;
      position: relative;
    }

    table.cal-grid tbody td.empty-cell {
      background-color: #f5f5f5;
    }

    table.cal-grid tbody td.sun-cell,
    table.cal-grid tbody td.second-sat {
      background-color: var(--cal-red-soft);
    }

    .cell-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 3px;
    }

    .date-num {
      font-size: 28px;
      font-weight: 900;
      line-height: 1;
      color: var(--cal-text);
    }

    .sun-cell .date-num,
    .second-sat .date-num {
      color: var(--cal-red);
    }

    .time-tag {
      font-size: 9px;
      font-weight: 700;
      color: #555;
      background-color: #eeeeee;
      padding: 1px 4px;
      border-radius: 2px;
      white-space: nowrap;
    }

    .sun-cell .time-tag,
    .second-sat .time-tag {
      background-color: #f8d7da;
      color: var(--cal-red);
    }

    .class-box {
      font-size: 10.5px;
      line-height: 1.25;
      font-weight: 700;
      color: #1f1f1f;
      margin-top: 2px;
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .class-code {
      display: inline-block;
      font-size: 9px;
      font-weight: 800;
      color: var(--cal-red);
      margin-right: 3px;
    }

    .class-sub {
      font-size: 9.5px;
      color: #444;
      font-weight: 600;
      display: block;
      margin-top: 1px;
    }

    .sat-note {
      font-size: 9.5px;
      color: #777;
      font-style: italic;
      margin-top: 6px;
    }

    .special-tag {
      display: inline-block;
      font-size: 8.5px;
      font-weight: 800;
      text-transform: uppercase;
      color: #fff;
      background-color: var(--cal-red);
      padding: 1px 4px;
      border-radius: 2px;
      margin-bottom: 2px;
    }

    .draggable-subject {
      cursor: grab;
      padding: 2px 3px;
      border-radius: 3px;
      transition: background-color 0.15s, box-shadow 0.15s;
      user-select: none;
    }

    .draggable-subject:hover {
      background-color: #fff3e0;
      box-shadow: 0 0 0 1px var(--cal-red);
    }

    .draggable-subject:active {
      cursor: grabbing;
    }

    .draggable-subject.dragging {
      opacity: 0.4;
    }

    .drop-target {
      outline: 2px dashed var(--cal-red);
      outline-offset: -2px;
      background-color: #fff8e1 !important;
    }

    .cal-footer {
      margin-top: 10px;
      border: 1.5px solid var(--cal-red);
      padding: 6px 8px;
      background-color: #fafafa;
    }

    .footer-title {
      font-size: 11px;
      font-weight: 800;
      color: var(--cal-red);
      text-transform: uppercase;
      letter-spacing: 0.5px;
      border-bottom: 1px solid #d4b2b2;
      padding-bottom: 3px;
      margin-bottom: 5px;
    }

    table.faculty-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 10px;
    }

    table.faculty-table td {
      padding: 2px 6px;
      border-bottom: 1px dotted #ccc;
      vertical-align: top;
    }

    table.faculty-table tr:last-child td {
      border-bottom: none;
    }

    .f-code {
      font-weight: 800;
      color: var(--cal-red);
      white-space: nowrap;
      width: 9%;
    }

    .f-sub {
      font-weight: 600;
      width: 26%;
    }

    .f-name {
      color: #444;
      width: 15%;
    }

    .footer-bottom-note {
      margin-top: 5px;
      font-size: 9.5px;
      color: #555;
      text-align: center;
    }

    @page {
      size: A4 landscape;
      margin: 8mm;
    }

    @media print {
      body {
        background-color: #fff;
        padding: 0;
      }
      .toolbar {
        display: none;
      }
      .calendar-sheet {
        max-width: 100%;
        box-shadow: none;
        outline: none;
        border: 2.5px solid var(--cal-red);
        padding: 8px 10px 10px;
      }
      table.cal-grid tbody td {
        height: 76px;
      }
      .draggable-subject {
        cursor: default;
      }
    }
  </style>
</head>
<body>

  <div class="toolbar">
    <div class="toolbar-info">
      <strong>January 2027 – S6 WP Timetable Calendar</strong> &bull; College of Engineering Thalassery (Dept. of Civil Engineering)
      <br /><span style="font-size:11px;color:#666;">Drag any subject block to another day, then click <b>Save Layout</b> to bake the final arrangement into the HTML file.</span>
    </div>
    <div class="toolbar-actions">
      <span id="saveStatus" class="save-status"></span>
      <button class="btn-save" id="btnSave">Save Layout</button>
      <button class="btn-print" onclick="window.print()">Print / Save as PDF</button>
    </div>
  </div>

  <div class="calendar-sheet" id="calendarSheet">
    <div class="cal-header">
      <div class="header-left">
        College of Engineering Thalassery<br />
        Department of Civil Engineering
      </div>

      <div class="header-center">
        <div class="year-month">
          <span class="year-num">2027</span>
          <div class="month-name-block">
            <span class="month-ml">ജനുവരി</span>
            <span class="month-en">JANUARY</span>
          </div>
        </div>
      </div>

      <div class="header-right">
        S6 WP TIMETABLE<br />
        <span class="header-badge">5:00 – 8:00 PM</span>
      </div>
    </div>

    <table class="cal-grid" id="calGrid">
      <thead>
        <tr>
          <th class="sun-head">
            <span class="day-ml">ഞായർ</span>
            <span class="day-en">SUNDAY</span>
          </th>
          <th>
            <span class="day-ml">തിങ്കൾ</span>
            <span class="day-en">MONDAY</span>
          </th>
          <th>
            <span class="day-ml">ചൊവ്വ</span>
            <span class="day-en">TUESDAY</span>
          </th>
          <th>
            <span class="day-ml">ബുധൻ</span>
            <span class="day-en">WEDNESDAY</span>
          </th>
          <th>
            <span class="day-ml">വ്യാഴം</span>
            <span class="day-en">THURSDAY</span>
          </th>
          <th>
            <span class="day-ml">വെള്ളി</span>
            <span class="day-en">FRIDAY</span>
          </th>
          <th>
            <span class="day-ml">ശനി</span>
            <span class="day-en">SATURDAY</span>
          </th>
        </tr>
      </thead>
      <tbody id="calBody">
        <!-- Week 1 -->
        <tr>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td>
            <div class="cell-top">
              <span class="date-num">1</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="GCEST605">
                <span class="class-code">GCEST605</span> Design Thinking &amp; Product Dev.
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">2</span>
            </div>
            <div class="sat-note">No scheduled class</div>
          </td>
        </tr>

        <!-- Week 2 -->
        <tr>
          <td class="sun-cell">
            <div class="cell-top">
              <span class="date-num">3</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="OECET614">
                <span class="class-code">OECET614</span> OE (Open Elective)
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">4</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET601">
                <span class="class-code">PCCET601</span> Quantity Surveying &amp; Valuation
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">5</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PECET633">
                <span class="class-code">PECET633</span> Ground Improvement Techniques
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">6</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET602">
                <span class="class-code">PCCET602</span> Design of Steel Structures
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">7</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="GCEST605">
                <span class="class-code">GCEST605</span> Design Thinking &amp; Product Dev.
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">8</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PBCET604">
                <span class="class-code">PBCET604</span> Construction Project Management
              </div>
            </div>
          </td>
          <td class="second-sat">
            <div class="cell-top">
              <span class="date-num">9</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <span class="special-tag">2nd Saturday</span>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCEL607">
                <span class="class-code">PCCEL607</span> Transp. Lab / <span class="class-code">PCCEP608</span> Mini Proj.
              </div>
              <div class="draggable-subject" draggable="true" data-subject="PCCEL609">
                <span class="class-code">PCCEL609</span> Environmental Engg. Lab
              </div>
            </div>
          </td>
        </tr>

        <!-- Week 3 -->
        <tr>
          <td class="sun-cell">
            <div class="cell-top">
              <span class="date-num">10</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="OECET614">
                <span class="class-code">OECET614</span> OE (Open Elective)
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">11</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET601">
                <span class="class-code">PCCET601</span> Quantity Surveying &amp; Valuation
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">12</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PECET633">
                <span class="class-code">PECET633</span> Ground Improvement Techniques
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">13</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET602">
                <span class="class-code">PCCET602</span> Design of Steel Structures
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">14</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="GCEST605">
                <span class="class-code">GCEST605</span> Design Thinking &amp; Product Dev.
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">15</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PBCET604">
                <span class="class-code">PBCET604</span> Construction Project Management
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">16</span>
            </div>
            <div class="sat-note">No scheduled class</div>
          </td>
        </tr>

        <!-- Week 4 -->
        <tr>
          <td class="sun-cell">
            <div class="cell-top">
              <span class="date-num">17</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="OECET614">
                <span class="class-code">OECET614</span> OE (Open Elective)
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">18</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET601">
                <span class="class-code">PCCET601</span> Quantity Surveying &amp; Valuation
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">19</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PECET633">
                <span class="class-code">PECET633</span> Ground Improvement Techniques
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">20</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET602">
                <span class="class-code">PCCET602</span> Design of Steel Structures
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">21</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="GCEST605">
                <span class="class-code">GCEST605</span> Design Thinking &amp; Product Dev.
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">22</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PBCET604">
                <span class="class-code">PBCET604</span> Construction Project Management
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">23</span>
            </div>
            <div class="sat-note">No scheduled class</div>
          </td>
        </tr>

        <!-- Week 5 -->
        <tr>
          <td class="sun-cell">
            <div class="cell-top">
              <span class="date-num">24</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="OECET614">
                <span class="class-code">OECET614</span> OE (Open Elective)
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">25</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET601">
                <span class="class-code">PCCET601</span> Quantity Surveying &amp; Valuation
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">26</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PECET633">
                <span class="class-code">PECET633</span> Ground Improvement Techniques
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">27</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PCCET602">
                <span class="class-code">PCCET602</span> Design of Steel Structures
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">28</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="GCEST605">
                <span class="class-code">GCEST605</span> Design Thinking &amp; Product Dev.
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">29</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="PBCET604">
                <span class="class-code">PBCET604</span> Construction Project Management
              </div>
            </div>
          </td>
          <td>
            <div class="cell-top">
              <span class="date-num">30</span>
            </div>
            <div class="sat-note">No scheduled class</div>
          </td>
        </tr>

        <!-- Week 6 -->
        <tr>
          <td class="sun-cell">
            <div class="cell-top">
              <span class="date-num">31</span>
              <span class="time-tag">5–8 PM</span>
            </div>
            <div class="class-box">
              <div class="draggable-subject" draggable="true" data-subject="OECET614">
                <span class="class-code">OECET614</span> OE (Open Elective)
              </div>
            </div>
          </td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
          <td class="empty-cell"></td>
        </tr>
      </tbody>
    </table>

    <div class="cal-footer">
      <div class="footer-title">S6 WP – Course &amp; Faculty Details</div>
      <table class="faculty-table">
        <tr>
          <td class="f-code">OECET614</td>
          <td class="f-sub">Open Elective</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">PCCET601</td>
          <td class="f-sub">Quantity Surveying &amp; Valuation</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">PCCET602</td>
          <td class="f-sub">Design of Steel Structures</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">PECET633</td>
          <td class="f-sub">Ground Improvement Techniques</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">PBCET604</td>
          <td class="f-sub">Construction Project Management</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">GCEST605</td>
          <td class="f-sub">Design Thinking &amp; Product Dev.</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">PCCEL607</td>
          <td class="f-sub">Transportation Lab</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">PCCEP608</td>
          <td class="f-sub">Mini Project</td>
          <td class="f-name">–</td>
        </tr>
        <tr>
          <td class="f-code">PCCEL609</td>
          <td class="f-sub">Environmental Engg. Lab</td>
          <td class="f-name">–</td>
        </tr>
      </table>
      <div class="footer-bottom-note">
        * 2nd Saturday: Labs / Mini Project (5:00 – 8:00 PM) &bull; All other days: Theory classes (5:00 – 8:00 PM) &bull; Drag subjects to reschedule
      </div>
    </div>
  </div>

  <script>
    (function() {
      const draggables = document.querySelectorAll('.draggable-subject');
      const cells = document.querySelectorAll('table.cal-grid tbody td');
      const saveBtn = document.getElementById('btnSave');
      const saveStatus = document.getElementById('saveStatus');

      let draggedEl = null;

      function bindDraggables(els) {
        els.forEach(el => {
          el.addEventListener('dragstart', function(e) {
            draggedEl = this;
            this.classList.add('dragging');
            e.dataTransfer.effectAllowed = 'move';
            e.dataTransfer.setData('text/plain', this.dataset.subject || '');
          });
          el.addEventListener('dragend', function() {
            this.classList.remove('dragging');
            draggedEl = null;
            document.querySelectorAll('.drop-target').forEach(c => c.classList.remove('drop-target'));
          });
        });
      }

      bindDraggables(draggables);

      function getOrCreateClassBox(cell) {
        let box = cell.querySelector('.class-box');
        if (!box) {
          const satNote = cell.querySelector('.sat-note');
          if (satNote) satNote.remove();
          box = document.createElement('div');
          box.className = 'class-box';
          cell.appendChild(box);
        }
        return box;
      }

      cells.forEach(cell => {
        cell.addEventListener('dragover', function(e) {
          e.preventDefault();
          e.dataTransfer.dropEffect = 'move';
          if (!cell.classList.contains('empty-cell')) {
            cell.classList.add('drop-target');
          }
        });
        cell.addEventListener('dragleave', function() {
          cell.classList.remove('drop-target');
        });
        cell.addEventListener('drop', function(e) {
          e.preventDefault();
          cell.classList.remove('drop-target');
          if (!draggedEl || cell.classList.contains('empty-cell')) return;
          const targetBox = getOrCreateClassBox(cell);
          if (!targetBox) return;
          const sourceBox = draggedEl.parentElement;
          if (sourceBox) sourceBox.removeChild(draggedEl);
          targetBox.appendChild(draggedEl);
        });
      });

      cells.forEach(cell => {
        if (cell.classList.contains('empty-cell')) {
          cell.addEventListener('dragover', e => e.preventDefault());
          cell.addEventListener('drop', e => e.preventDefault());
        }
      });

      // ----- SAVE LAYOUT: export current DOM back to a standalone HTML file -----
      saveBtn.addEventListener('click', function() {
        // 1. Serialize the current calendar sheet HTML (with the dragged positions baked in)
        const sheet = document.getElementById('calendarSheet');
        const sheetClone = sheet.cloneNode(true);

        // Remove transient drag/drop classes from the clone
        sheetClone.querySelectorAll('.dragging').forEach(el => el.classList.remove('dragging'));
        sheetClone.querySelectorAll('.drop-target').forEach(el => el.classList.remove('drop-target'));

        const updatedSheetHTML = sheetClone.outerHTML;

        // 2. Build a full standalone HTML document that embeds the updated sheet
        const doctype = '<!DOCTYPE html>\n';
        const headStart = '<html lang="en">\n<head>\n';
        const meta = '  <meta charset="UTF-8" />\n  <meta name="viewport" content="width=device-width, initial-scale=1.0" />\n  <title>January 2027 – S6 WP Timetable Calendar</title>\n';
        const styleTag = document.querySelector('style').outerHTML;
        const headEnd = '</head>\n<body>\n';
        const toolbarHTML = document.querySelector('.toolbar').outerHTML;
        const bodyEnd = '\n</body>\n</html>';

        const fullHTML = doctype + headStart + meta + '  ' + styleTag + '\n' + headEnd +
          '  ' + toolbarHTML + '\n' +
          '  ' + updatedSheetHTML + '\n' +
          '  <script>\n' +
          '    // Re-bind drag-and-drop on load (same logic as original page)\n' +
          '    (function() {\n' +
          '      const draggables = document.querySelectorAll(".draggable-subject");\n' +
          '      const cells = document.querySelectorAll("table.cal-grid tbody td");\n' +
          '      const saveBtn = document.getElementById("btnSave");\n' +
          '      const saveStatus = document.getElementById("saveStatus");\n' +
          '      let draggedEl = null;\n' +
          '      function bindDraggables(els) {\n' +
          '        els.forEach(el => {\n' +
          '          el.addEventListener("dragstart", function(e) {\n' +
          '            draggedEl = this;\n' +
          '            this.classList.add("dragging");\n' +
          '            e.dataTransfer.effectAllowed = "move";\n' +
          '            e.dataTransfer.setData("text/plain", this.dataset.subject || "");\n' +
          '          });\n' +
          '          el.addEventListener("dragend", function() {\n' +
          '            this.classList.remove("dragging");\n' +
          '            draggedEl = null;\n' +
          '            document.querySelectorAll(".drop-target").forEach(c => c.classList.remove("drop-target"));\n' +
          '          });\n' +
          '        });\n' +
          '      }\n' +
          '      bindDraggables(draggables);\n' +
          '      function getOrCreateClassBox(cell) {\n' +
          '        let box = cell.querySelector(".class-box");\n' +
          '        if (!box) {\n' +
          '          const satNote = cell.querySelector(".sat-note");\n' +
          '          if (satNote) satNote.remove();\n' +
          '          box = document.createElement("div");\n' +
          '          box.className = "class-box";\n' +
          '          cell.appendChild(box);\n' +
          '        }\n' +
          '        return box;\n' +
          '      }\n' +
          '      cells.forEach(cell => {\n' +
          '        cell.addEventListener("dragover", function(e) {\n' +
          '          e.preventDefault();\n' +
          '          e.dataTransfer.dropEffect = "move";\n' +
          '          if (!cell.classList.contains("empty-cell")) cell.classList.add("drop-target");\n' +
          '        });\n' +
          '        cell.addEventListener("dragleave", function() { cell.classList.remove("drop-target"); });\n' +
          '        cell.addEventListener("drop", function(e) {\n' +
          '          e.preventDefault();\n' +
          '          cell.classList.remove("drop-target");\n' +
          '          if (!draggedEl || cell.classList.contains("empty-cell")) return;\n' +
          '          const targetBox = getOrCreateClassBox(cell);\n' +
          '          if (!targetBox) return;\n' +
          '          const sourceBox = draggedEl.parentElement;\n' +
          '          if (sourceBox) sourceBox.removeChild(draggedEl);\n' +
          '          targetBox.appendChild(draggedEl);\n' +
          '        });\n' +
          '      });\n' +
          '      cells.forEach(cell => {\n' +
          '        if (cell.classList.contains("empty-cell")) {\n' +
          '          cell.addEventListener("dragover", e => e.preventDefault());\n' +
          '          cell.addEventListener("drop", e => e.preventDefault());\n' +
          '        }\n' +
          '      });\n' +
          '    })();\n' +
          '  <\/script>';

        // 3. Trigger download
        const blob = new Blob([fullHTML], { type: 'text/html' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'S6_WP_Timetable_January_2027.html';
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);

        saveStatus.textContent = '✓ Saved! Check downloads.';
        setTimeout(() => { saveStatus.textContent = ''; }, 4000);
      });
    })();
  </script>

</body>
</html>
