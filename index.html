<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>รายการยืม-คืน (Borrow List)</title>
  <style>
    :root {
      --bg-color: #f8fafc;
      --card-bg: #ffffff;
      --text-main: #1e293b;
      --text-muted: #64748b;
      --border-color: #e2e8f0;
      --primary: #2563eb;
      --primary-hover: #1d4ed8;
      --error-bg: #fef2f2;
      --error-border: #f87171;
      --error-text: #991b1b;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
      background-color: var(--bg-color);
      color: var(--text-main);
      line-height: 1.5;
      padding: 16px;
    }

    .container {
      max-width: 1024px; /* เหมาะสมกับหน้าจอ iPad ทั้งแนวตั้ง (768px) และแนวนอน (1024px) */
      margin: 0 auto;
    }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 12px;
      margin-bottom: 20px;
    }

    h1 {
      font-size: 1.5rem;
      font-weight: 600;
    }

    button {
      background-color: var(--primary);
      color: #ffffff;
      border: none;
      padding: 8px 16px;
      border-radius: 6px;
      font-size: 0.95rem;
      cursor: pointer;
      transition: background-color 0.2s;
    }

    button:hover {
      background-color: var(--primary-hover);
    }

    button:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }

    /* แผงแสดง Error */
    #error-panel {
      display: none;
      background-color: var(--error-bg);
      border: 1px solid var(--error-border);
      color: var(--error-text);
      padding: 16px;
      border-radius: 8px;
      margin-bottom: 20px;
      word-break: break-word;
    }

    #error-panel h2 {
      font-size: 1.05rem;
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    #error-details {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 0.85rem;
      background: rgba(255, 255, 255, 0.6);
      padding: 8px;
      border-radius: 4px;
      margin-top: 8px;
      white-space: pre-wrap;
    }

    /* ครอบตารางเพื่อป้องกันการล้นจอ iPad */
    .table-card {
      background: var(--card-bg);
      border-radius: 8px;
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
      border: 1px solid var(--border-color);
      width: 100%;
      overflow-x: auto; /* เลื่อนแนวนอนได้เฉพาะในกรอบตารางหากจอแคบมาก */
      -webkit-overflow-scrolling: touch;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      table-layout: fixed; /* บังคับสัดส่วนคอลัมน์ไม่ให้ดันตารางทะลุจอ */
    }

    th, td {
      padding: 12px 14px;
      border-bottom: 1px solid var(--border-color);
      word-wrap: break-word;
      overflow-wrap: break-word;
      vertical-align: top;
    }

    th {
      background-color: #f1f5f9;
      font-weight: 600;
      font-size: 0.9rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.03em;
    }

    tr:last-child td {
      border-bottom: none;
    }

    tr:hover td {
      background-color: #f8fafc;
    }

    /* กำหนดสัดส่วนคอลัมน์ให้พอดีกับ iPad (รวม 100%) */
    .col-id { width: 10%; }
    .col-item { width: 32%; }
    .col-borrower { width: 24%; }
    .col-status { width: 14%; }
    .col-date { width: 20%; }

    /* ป้ายสถานะ */
    .badge {
      display: inline-block;
      padding: 3px 8px;
      border-radius: 9999px;
      font-size: 0.8rem;
      font-weight: 500;
      background-color: #e2e8f0;
      color: #334155;
    }

    .badge.borrowed, .badge.active, .badge.pending {
      background-color: #fef3c7;
      color: #92400e;
    }

    .badge.returned, .badge.completed {
      background-color: #dcfce7;
      color: #166534;
    }

    .status-message {
      text-align: center;
      padding: 32px 16px;
      color: var(--text-muted);
    }

    /* ปรับแต่งเพิ่มเติมสำหรับ iPad แนวตั้ง (768px) */
    @media (max-width: 768px) {
      th, td {
        padding: 10px 8px;
        font-size: 0.9rem;
      }
      .col-id { width: 12%; }
      .col-item { width: 30%; }
      .col-borrower { width: 22%; }
      .col-status { width: 16%; }
      .col-date { width: 20%; }
    }
  </style>
</head>
<body>

  <div class="container">
    <header>
      <h1>รายการยืม-คืน (Borrow)</h1>
      <button id="refresh-btn" type="button" onclick="fetchBorrowData()">รีเฟรชข้อมูล</button>
    </header>

    <!-- แผงแสดง Error -->
    <div id="error-panel" role="alert">
      <h2>⚠️ เกิดข้อผิดพลาดในการโหลดข้อมูล</h2>
      <div id="error-summary"></div>
      <pre id="error-details"></pre>
    </div>

    <!-- ตารางแสดงข้อมูล -->
    <div class="table-card">
      <table>
        <thead>
          <tr>
            <th class="col-id">ID</th>
            <th class="col-item">รายการ (Item)</th>
            <th class="col-borrower">ผู้ยืม (Borrower)</th>
            <th class="col-status">สถานะ (Status)</th>
            <th class="col-date">วันที่สร้าง (Created At)</th>
          </tr>
        </thead>
        <tbody id="table-body">
          <tr>
            <td colspan="5" class="status-message">กำลังโหลดข้อมูล...</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>

  <script>
    // ตัดช่องว่างที่อาจติดมากับ URL ออกเพื่อความถูกต้อง
    const BASE_URL = 'https://mutdyagymshdlhhucwhz.supabase.co/rest/v1/';
    const API_KEY = 'sb_publishable_L1-6GdTit80Xt7BB2DDOGg_O_jNFn1-';
    const TABLE_NAME = 'borrow';

    const tableBody = document.getElementById('table-body');
    const errorPanel = document.getElementById('error-panel');
    const errorSummary = document.getElementById('error-summary');
    const errorDetails = document.getElementById('error-details');
    const refreshBtn = document.getElementById('refresh-btn');

    function showError(summary, details = '') {
      errorSummary.textContent = summary;
      if (details) {
        errorDetails.textContent = typeof details === 'object' 
          ? JSON.stringify(details, null, 2) 
          : String(details);
        errorDetails.style.display = '
