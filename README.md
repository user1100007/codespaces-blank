<!DOCTYPE html>

<html lang="km">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>ប្រព័ន្ធគ្រប់គ្រងសិស្ស</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+Khmer:wght@400;600;700&display=swap');

```
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Noto Sans Khmer', sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  padding: 20px;
}

.main-container {
  max-width: 1400px;
  margin: 0 auto;
}

.app-header {
  text-align: center;
  color: white;
  margin-bottom: 30px;
}

.app-header h1 {
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 8px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
}

.app-header p {
  font-size: 16px;
  opacity: 0.9;
}

.tab-navigation {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  background: rgba(255,255,255,0.1);
  padding: 10px;
  border-radius: 15px;
  backdrop-filter: blur(10px);
}

.tab-btn {
  flex: 1;
  padding: 15px 25px;
  font-family: 'Noto Sans Khmer', sans-serif;
  font-size: 16px;
  font-weight: 600;
  border: none;
  border-radius: 10px;
  cursor: pointer;
  background: rgba(255,255,255,0.2);
  color: white;
  transition: all 0.3s;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.tab-btn:hover {
  background: rgba(255,255,255,0.3);
  transform: translateY(-2px);
}

.tab-btn.active {
  background: white;
  color: #667eea;
  box-shadow: 0 6px 12px rgba(0,0,0,0.2);
}

.tab-content {
  display: none;
}

.tab-content.active {
  display: block;
  animation: fadeIn 0.4s;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.controls {
  max-width: 297mm;
  margin: 0 auto 15px;
  display: flex;
  gap: 10px;
  justify-content: center;
  flex-wrap: wrap;
  background: white;
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 4px 20px rgba(0,0,0,0.15);
}

.controls button, .controls select {
  padding: 12px 24px;
  font-family: 'Noto Sans Khmer', sans-serif;
  font-size: 15px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}

.controls select {
  background: white;
  border: 2px solid #d1d5db;
}

.controls label {
  align-self: center;
  font-weight: 600;
  color: #374151;
}

.btn-add { background: #10b981; color: white; }
.btn-add:hover { background: #059669; }
.btn-load { background: #059669; color: white; }
.btn-load:hover { background: #047857; }
.btn-save { background: #1e40af; color: white; }
.btn-save:hover { background: #1e3a8a; }
.btn-clear { background: #b91c1c; color: white; }
.btn-clear:hover { background: #991b1b; }
.btn-print { background: #7c3aed; color: white; }
.btn-print:hover { background: #6d28d9; }

.page {
  width: 297mm;
  min-height: 210mm;
  margin: 0 auto;
  background: white;
  padding: 15mm;
  box-shadow: 0 4px 20px rgba(0,0,0,0.2);
  border-radius: 5px;
}

.header {
  text-align: center;
  margin-bottom: 10px;
}

.header-title {
  font-weight: 700;
  font-size: 12px;
  line-height: 1.6;
}

.info-section {
  margin-bottom: 15px;
  font-size: 10px;
}

.info-row {
  display: flex;
  margin-bottom: 3px;
}

.info-label {
  font-weight: 600;
  width: 200px;
}

.info-value {
  flex: 1;
}

input[type="text"] {
  border: none;
  border-bottom: 1px dotted #666;
  background: transparent;
  font-family: 'Noto Sans Khmer', sans-serif;
  font-size: 10px;
  padding: 2px 4px;
  width: 100%;
}

input:focus {
  outline: none;
  background: #f0f9ff;
  border-bottom: 1px solid #2563eb;
}

.table-title {
  text-align: center;
  font-weight: 700;
  font-size: 14px;
  margin: 15px 0 10px;
  line-height: 1.5;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 9px;
  margin-bottom: 20px;
}

table th, table td {
  border: 1px solid #000;
  padding: 4px 2px;
  text-align: center;
}

table th {
  background: #f3f4f6;
  font-weight: 700;
  font-size: 8px;
}

table td.editable {
  background: #fff;
  cursor: text;
}

table td.editable:hover {
  background: #fef3c7;
}

table td input[type="number"] {
  width: 100%;
  text-align: center;
  border: none;
  background: transparent;
  font-size: 8px;
  padding: 1px;
}

table td input[type="number"]:focus {
  background: #dbeafe;
  outline: 1px solid #3b82f6;
}

table td[contenteditable="true"]:focus {
  background: #dbeafe;
  outline: 1px solid #3b82f6;
}

.align-left {
  text-align: left !important;
  padding-left: 4px;
}

.hide-on-print {
  display: table-cell;
}

.hide-score-inputs {
  display: table-cell;
}

.row-actions button {
  margin: 0 2px;
  padding: 3px 6px;
  font-size: 9px;
  cursor: pointer;
  border: none;
  border-radius: 4px;
  background: #ef4444;
  color: white;
}

.row-actions button:hover {
  background: #dc2626;
}

.gender-select {
  font-family: 'Noto Sans Khmer', sans-serif;
  padding: 2px;
  border: 1px solid #d1d5db;
  border-radius: 3px;
  font-size: 9px;
  width: 100%;
}

.summary-section {
  margin: 20px 0;
  padding: 15px;
  background: #f9fafb;
  border: 2px solid #d1d5db;
  border-radius: 8px;
  font-size: 11px;
}

.summary-section strong {
  font-weight: 700;
}

.summary-header {
  margin-bottom: 10px;
  font-weight: 700;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 15px;
  margin-top: 8px;
}

.stat-item {
  line-height: 1.8;
}

.age-columns {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 15px;
  margin-top: 10px;
}

.age-column {
  line-height: 1.6;
}

.signature-section {
  display: flex;
  justify-content: space-between;
  margin-top: 25px;
  font-size: 10px;
}

.signature-box {
  text-align: center;
  width: 30%;
}

.signature-date {
  margin-bottom: 5px;
  font-size: 9px;
}

.signature-line {
  margin-top: 50px;
  border-top: 1px solid #000;
  padding-top: 5px;
}

.total-row {
  background: #fef3c7 !important;
  font-weight: 700;
}

#import-input-roster, #import-input-scores {
  display: none;
}

@media print {
  body {
    background: white;
    padding: 0;
  }
  
  .app-header, .tab-navigation, .controls {
    display: none !important;
  }
  
  .page {
    box-shadow: none;
    margin: 0;
    padding: 10mm;
    page-break-after: always;
  }
  
  .row-actions, .hide-on-print {
    display: none !important;
  }
  
  table th.hide-on-print,
  table td.hide-on-print {
    display: none !important;
  }
  
  .hide-score-inputs {
    display: none !important;
  }
}
```

  </style>
</head>
<body>
  <div class="main-container">
    <div class="app-header">
      <h1>🎓 ប្រព័ន្ធគ្រប់គ្រងសិស្ស</h1>
      <p>បញ្ជីរាយនាម និង លទ្ធផលសិក្សាប្រចាំខែ</p>
    </div>

```
<div class="tab-navigation">
  <button class="tab-btn active" onclick="switchTab('roster')">
    📋 បញ្ជីរាយនាមសិស្ស
  </button>
  <button class="tab-btn" onclick="switchTab('scores')">
    📊 លទ្ធផលសិក្សាប្រចាំខែ
  </button>
</div>

<!-- TAB 1: បញ្ជីរាយនាមសិស្ស -->
<div id="roster-tab" class="tab-content active">
  <div class="controls">
    <label for="class-select-roster">ជ្រើសថ្នាក់:</label>
    <select id="class-select-roster">
      <option value="">-- បង្ហាញទាំងអស់ --</option>
      <option value="1A">1A</option>
      <option value="1B">1B</option>
      <option value="2A">2A</option>
      <option value="2B">2B</option>
      <option value="3A">3A</option>
      <option value="3B">3B</option>
      <option value="4A">4A</option>
      <option value="4B">4B</option>
      <option value="5A">5A</option>
      <option value="5B">5B</option>
      <option value="6A">6A</option>
      <option value="6B">6B</option>
      <option value="មត្តេយ្យចម្រុះ">មត្តេយ្យចម្រុះ</option>
      <option value="មត្តេយ្យខ្ពស់">មត្តេយ្យខ្ពស់</option>
    </select>
    <button class="btn-add" onclick="addNewStudentRoster()">➕ បន្ថែមសិស្ស</button>
    <button class="btn-load" onclick="document.getElementById('import-input-roster').click()">📁 បញ្ចូល CSV</button>
    <input type="file" id="import-input-roster" accept=".csv,text/csv">
    <button class="btn-save" onclick="exportCSVRoster()">💾 រក្សាទុក CSV</button>
    <button class="btn-clear" onclick="clearTableRoster()">🗑️ លុបទាំងអស់</button>
    <button class="btn-print" onclick="window.print()">🖨️ បោះពុម្ព</button>
  </div>

  <div class="page">
    <div class="header">
      <div class="header-title">ព្រះរាជាណាចក្រកម្ពុជា</div>
      <div class="header-title">ជាតិ សាសនា ព្រះមហាក្សត្រ</div>
    </div>

    <div class="info-section">
      <div class="info-row">
        <span class="info-label">ការិយាល័យអប់រំ យុវជន និងកីឡាស្រុក :</span>
        <span class="info-value"><input type="text" id="authority-roster" value="ភ្នំស្រុក"></span>
      </div>
      <div class="info-row">
        <span class="info-label">កម្រងសាលា : </span>
        <span class="info-value"><input type="text" id="unit-roster" value="ស្ពានស្រែង"></span>
      </div>
      <div class="info-row">
        <span class="info-label">ឈ្មោះសាលារៀន :</span>
        <span class="info-value"><input type="text" id="school-roster" value="សាលាបឋមសិក្សា រោគ"></span>
      </div>
    </div>

    <div class="table-title">
      បញ្ជីរាយនាមសិស្ស ថ្នាក់ទី <span id="show-class-roster">ទាំងអស់</span><br>
      ឆ្នាំសិក្សា 2025-2026
    </div>

    <table>
      <thead>
        <tr>
          <th rowspan="2">ល.រ</th>
          <th rowspan="2">អត្តលេខ</th>
          <th rowspan="2">គោត្តនាម - នាម</th>
          <th rowspan="2" class="hide-on-print">ថ្នាក់</th>
          <th rowspan="2">ភេទ</th>
          <th rowspan="2">ថ្ងៃខែឆ្នាំកំណើត</th>
          <th rowspan="2">អាយុ</th>
          <th colspan="2">ប្រភេទសិស្ស</th>
          <th colspan="5">ផ្សេងៗ</th>
          <th rowspan="2" class="row-actions">សកម្មភាព</th>
        </tr>
        <tr>
          <th>សិស្សថ្មី</th>
          <th>សិស្សត្រួត</th>
          <th>កំព្រាឳពុក</th>
          <th>កំព្រាម្ដាយ</th>
          <th>កំព្រាឳពុកម្ដាយ</th>
          <th>ពិការ</th>
          <th>ក្រីក្រ</th>
        </tr>
      </thead>
      <tbody id="table-body-roster"></tbody>
    </table>

    <div class="summary-section">
      <div class="summary-header">គណនា:</div>
      <div>បញ្ជាក់ សិស្សសរុបចំនួន <strong id="sum-total-roster">0</strong> នាក់ ស្រី <strong id="sum-total-female-roster">0</strong> នាក់</div>
      <div class="age-columns" id="age-breakdown-roster"></div>
    </div>

    <div class="signature-section">
      <div class="signature-box">
        <div class="signature-date">ថ្ងៃ ............ ខែ..........ឆ្នាំម្សាញ់ សប្ដស័ក ព.ស ២៥៦៩</div>
        <div class="signature-date">ស្ពានស្រែង ថ្ងៃទី....... ខែ ......... ឆ្នាំ ២០២៦</div>
        <div><strong>ប្រធានកម្រង</strong></div>
        <div class="signature-line">(ហត្ថលេខា និងត្រា)</div>
      </div>
      <div class="signature-box">
        <div class="signature-date">ថ្ងៃ ............ ខែ..........ឆ្នាំម្សាញ់ សប្ដស័ក ព.ស ២៥៦៩</div>
        <div class="signature-date">រោគ ថ្ងៃទី....... ខែ ......... ឆ្នាំ២០២៦</div>
        <div><strong>នាយកសាលា</strong></div>
        <div class="signature-line">(ហត្ថលេខា)</div>
      </div>
      <div class="signature-box">
        <div class="signature-date">ថ្ងៃ ............ ខែ..........ឆ្នាំម្សាញ់ សប្ដស័ក ព.ស ២៥៦៩</div>
        <div class="signature-date">រោគ ថ្ងៃទី....... ខែ ......... ឆ្នាំ២០២៦</div>
        <div><strong>គ្រូបន្ទុកថ្នាក់</strong></div>
        <div class="signature-line">(ហត្ថលេខា)</div>
      </div>
    </div>
  </div>
</div>

<!-- TAB 2: លទ្ធផលសិក្សាប្រចាំខែ -->
<div id="scores-tab" class="tab-content">
  <div class="controls">
    <label for="month-select">ជ្រើសរើសខែ:</label>
    <select id="month-select">
      <option value="">-- បង្ហាញខែទាំងអស់ --</option>
      <option value="តុលា">តុលា</option>
      <option value="វិច្ឆិកា">វិច្ឆិកា</option>
      <option value="ធ្នូ">ធ្នូ</option>
      <option value="មករា">មករា</option>
      <option value="កុម្ភៈ">កុម្ភៈ</option>
      <option value="មីនា">មីនា</option>
      <option value="មេសា">មេសា</option>
      <option value="ឧសភា">ឧសភា</option>
      <option value="មិថុនា">មិថុនា</option>
    </select>
    <label for="class-select-scores">ជ្រើសថ្នាក់:</label>
    <select id="class-select-scores">
      <option value="">-- បង្ហាញទាំងអស់ --</option>
      <option value="1A">1A</option>
      <option value="1B">1B</option>
      <option value="2A">2A</option>
      <option value="2B">2B</option>
      <option value="3A">3A</option>
      <option value="3B">3B</option>
      <option value="4A">4A</option>
      <option value="4B">4B</option>
      <option value="5A">5A</option>
      <option value="5B">5B</option>
      <option value="6A">6A</option>
      <option value="6B">6B</option>
      <option value="មត្តេយ្យចម្រុះ">មត្តេយ្យចម្រុះ</option>
      <option value="មត្តេយ្យខ្ពស់">មត្តេយ្យខ្ពស់</option>
    </select>
    <button class="btn-add" onclick="addNewStudentScores()">➕ បន្ថែមសិស្ស</button>
    <button class="btn-load" onclick="document.getElementById('import-input-scores').click()">📁 បញ្ចូល CSV</button>
    <input type="file" id="import-input-scores" accept=".csv,text/csv">
    <button class="btn-save" onclick="exportCSVScores()">💾 រក្សាទុក CSV</button>
    <button class="btn-clear" onclick="clearTableScores()">🗑️ លុបទាំងអស់</button>
    <button class="btn-print" onclick="window.print()">🖨️ បោះពុម្ព</button>
  </div>

  <div class="page">
    <div class="header">
      <div class="header-title">ព្រះរាជាណាចក្រកម្ពុជា</div>
      <div class="header-title">ជាតិ សាសនា ព្រះមហាក្សត្រ</div>
    </div>

    <div class="info-section">
      <div class="info-row">
        <span class="info-label">ការិយាល័យអប់រំ យុវជន និងកីឡាស្រុក :</span>
        <span class="info-value"><input type="text" id="authority-scores" value="ភ្នំស្រុក"></span>
      </div>
      <div class="info-row">
        <span class="info-label">កម្រងសាលា : </span>
        <span class="info-value"><input type="text" id="unit-scores" value="ស្ពានស្រែង"></span>
      </div>
      <div class="info-row">
        <span class="info-label">ឈ្មោះសាលារៀន :</span>
        <span class="info-value"><input type="text" id="school-scores" value="សាលាបឋមសិក្សា រោគ"></span>
      </div>
    </div>

    <div class="table-title">
      <div>លទ្ធផលសិក្សាប្រចាំខែ <span id="show-month">ធ្នូ</span> ថ្នាក់ទី <span id="show-class-scores">1A</span></div>
      <div>ឆ្នាំសិក្សា ២០២៥-២០២៦</div>
    </div>

    <table>
      <thead>
        <tr>
          <th rowspan="3">ល.រ</th>
          <th rowspan="3">អត្តលេខ</th>
          <th rowspan="3">គោត្តនាម-នាម</th>
          <th rowspan="3" class="hide-on-print">ថ្នាក់</th>
          <th rowspan="3">ភេទ</th>
          <th rowspan="3">ថ្ងៃខែឆ្នាំកំណើត</th>
          <th rowspan="3">អាយុ</th>
          <th colspan="4" class="hide-score-inputs">ភាសាខ្មែរ</th>
          <th colspan="5" class="hide-score-inputs">គណិតវិទ្យា</th>
          <th rowspan="2" class="hide-score-inputs">វិទ្យាសាស្ត្រ</th>
          <th rowspan="2" class="hide-score-inputs">សិក្សាសង្គម</th>
          <th colspan="3" class="hide-score-inputs">អប់រំកាយ សុខភាព សិល្បៈ</th>
          <th rowspan="2" class="hide-score-inputs">អប់រំបំណិនជីវិត</th>
          <th rowspan="2" class="hide-score-inputs">ភាសាបរទេស</th>
          <th rowspan="3">សរុប</th>
          <th rowspan="3">មធ្យមភាគ</th>
          <th rowspan="3">ចំណាត់ថ្នាក់</th>
          <th rowspan="3">និទ្ទេស</th>
          <th rowspan="3" class="row-actions">សកម្មភាព</th>
        </tr>
        <tr>
          <th class="hide-score-inputs">សមត្ថភាពស្ដប់</th>
          <th class="hide-score-inputs">សមត្ថភាពសរសេរ</th>
          <th class="hide-score-inputs">សមត្ថភាពអាន</th>
          <th class="hide-score-inputs">សមត្ថភាពនិយាយ</th>
          <th class="hide-score-inputs">ចំនួន</th>
          <th class="hide-score-inputs">រង្វាស់រង្វាល់</th>
          <th class="hide-score-inputs">ធរណីមាត្រ</th>
          <th class="hide-score-inputs">ពីជគណិត</th>
          <th class="hide-score-inputs">ស្ថិតិ</th>
          <th class="hide-score-inputs">គេហវិទ្យា-អប់រំសិល្បៈ</th>
          <th class="hide-score-inputs">អប់រំកាយ-កីឡា</th>
          <th class="hide-score-inputs">សុខភាព-អនាម័យ</th>
        </tr>
        <tr>
          <th colspan="4" class="hide-score-inputs"></th>
          <th colspan="5" class="hide-score-inputs"></th>
          <th class="hide-score-inputs"></th>
          <th class="hide-score-inputs"></th>
          <th colspan="3" class="hide-score-inputs"></th>
          <th class="hide-score-inputs"></th>
          <th class="hide-score-inputs"></th>
        </tr>
      </thead>
      <tbody id="table-body-scores"></tbody>
    </table>

    <div class="summary-section">
      <div class="stats-grid">
        <div class="stat-item">
          <div><strong>• ចំនួនសិស្សសរុប:</strong> <span id="sum-total-scores">0</span> នាក់ (ស្រី: <span id="sum-female-scores">0</span> នាក់)</div>
          <div><strong>• និទ្ទេស A:</strong> <span id="grade-a">0</span> នាក់ (ស្រី: <span id="grade-a-f">0</span> នាក់)</div>
          <div><strong>• និទ្ទេស B:</strong> <span id="grade-b">0</span> នាក់ (ស្រី: <span id="grade-b-f">0</span> នាក់)</div>
          <div><strong>• និទ្ទេស C:</strong> <span id="grade-c">0</span> នាក់ (ស្រី: <span id="grade-c-f">0</span> នាក់)</div>
        </div>
        <div class="stat-item">
          <div style="visibility:hidden">•</div>
          <div><strong>• និទ្ទេស D:</strong> <span id="grade-d">0</span> នាក់ (ស្រី: <span id="grade-d-f">0</span> នាក់)</div>
          <div><strong>• និទ្ទេស E:</strong> <span id="grade-e">0</span> នាក់ (ស្រី: <span id="grade-e-f">0</span> នាក់)</div>
          <div><strong>• និទ្ទេស F:</strong> <span id="grade-f">0</span> នាក់ (ស្រី: <span id="grade-f-f">0</span> នាក់)</div>
        </div>
      </div>
    </div>

    <div class="signature-section">
      <div class="signature-box">
        <div class="signature-date">ថ្ងៃ ............ ខែ..........ឆ្នាំម្សាញ់ សប្ដស័ក ព.ស ២៥៦៩</div>
        <div class="signature-date">រោគ ថ្ងៃទី....... ខែ ......... ឆ្នាំ២០២៦</div>
        <div><strong>នាយកសាលា</strong></div>
        <div class="signature-line">(ហត្ថលេខា)</div>
      </div>
      <div class="signature-box">
        <div class="signature-date">ថ្ងៃ ............ ខែ..........ឆ្នាំម្សាញ់ សប្ដស័ក ព.ស ២៥៦៩</div>
        <div class="signature-date">រោគ ថ្ងៃទី....... ខែ ......... ឆ្នាំ២០២៦</div>
        <div><strong>គ្រូបន្ទុកថ្នាក់</strong></div>
        <div class="signature-line">(ហត្ថលេខា)</div>
      </div>
    </div>
  </div>
</div>
```

  </div>

  <script src="https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js"></script>

  <script>
    let studentsRoster = [];
    let studentIDCounterRoster = 0;
    let studentsScores = [];
    let studentIDCounterScores = 0;

    function switchTab(tabName) {
      const tabs = document.querySelectorAll('.tab-content');
      const btns = document.querySelectorAll('.tab-btn');
      
      tabs.forEach(function(tab) { tab.classList.remove('active'); });
      btns.forEach(function(btn) { btn.classList.remove('active'); });
      
      if(tabName === 'roster') {
        document.getElementById('roster-tab').classList.add('active');
        btns[0].classList.add('active');
      } else {
        document.getElementById('scores-tab').classList.add('active');
        btns[1].classList.add('active');
      }
    }

    function calculateAge(birthdateStr) {
      if(!birthdateStr) return '';
      const parts = birthdateStr.split(/[\/\-\.]/);
      if(parts.length !== 3) return '';
      const day = parseInt(parts[0], 10);
      const month = parseInt(parts[1], 10) - 1;
      const year = parseInt(parts[2], 10);
      const birthDate = new Date(year, month, day);
      const today = new Date();
      let age = today.getFullYear() - birthDate.getFullYear();
      const m = today.getMonth() - birthDate.getMonth();
      if (m < 0 || (m === 0 && today.getDate() < birthDate.getDate())) {
        age--;
      }
      return age;
    }

    function renderTableRoster() {
      const filterClass = document.getElementById('class-select-roster').value;
      document.getElementById('show-class-roster').textContent = filterClass || 'ទាំងអស់';
      
      const tbody = document.getElementById('table-body-roster');
      tbody.innerHTML = '';
      
      let filtered = filterClass ? studentsRoster.filter(function(s) { return s.class === filterClass; }) : studentsRoster;
      
      filtered.forEach(function(s, idx) {
        const age = calculateAge(s.dob);
        const tr = document.createElement('tr');
        tr.innerHTML = '<td>' + (idx + 1) + '</td>' +
          '<td contenteditable="true" class="editable" data-field="studentId" data-index="' + s.id + '">' + (s.studentId || '') + '</td>' +
          '<td contenteditable="true" class="editable align-left" data-field="name" data-index="' + s.id + '">' + s.name + '</td>' +
          '<td class="hide-on-print" contenteditable="true" class="editable" data-field="class" data-index="' + s.id + '">' + s.class + '</td>' +
          '<td><select class="gender-select" data-field="gender" data-index="' + s.id + '">' +
          '<option value="ប្រុស"' + (s.gender === 'ប្រុស' ? ' selected' : '') + '>ប្រុស</option>' +
          '<option value="ស្រី"' + (s.gender === 'ស្រី' ? ' selected' : '') + '>ស្រី</option></select></td>' +
          '<td contenteditable="true" class="editable" data-field="dob" data-index="' + s.id + '">' + s.dob + '</td>' +
          '<td>' + age + '</td>' +
          '<td><input type="checkbox" data-field="newStudent" data-index="' + s.id + '"' + (s.newStudent ? ' checked' : '') + '></td>' +
          '<td><input type="checkbox" data-field="repeatStudent" data-index="' + s.id + '"' + (s.repeatStudent ? ' checked' : '') + '></td>' +
          '<td><input type="checkbox" data-field="fatherOrphan" data-index="' + s.id + '"' + (s.fatherOrphan ? ' checked' : '') + '></td>' +
          '<td><input type="checkbox" data-field="motherOrphan" data-index="' + s.id + '"' + (s.motherOrphan ? ' checked' : '') + '></td>' +
          '<td><input type="checkbox" data-field="bothOrphan" data-index="' + s.id + '"' + (s.bothOrphan ? ' checked' : '') + '></td>' +
          '<td><input type="checkbox" data-field="disabled" data-index="' + s.id + '"' + (s.disabled ? ' checked' : '') + '></td>' +
          '<td><input type="checkbox" data-field="poor" data-index="' + s.id + '"' + (s.poor ? ' checked' : '') + '></td>' +
          '<td class="row-actions"><button onclick="deleteStudentRoster(' + s.id + ')">❌</button></td>';
        tbody.appendChild(tr);
      });
      
      attachRosterListeners();
      updateSummaryRoster();
    }

    function attachRosterListeners() {
      document.querySelectorAll('#table-body-roster .editable').forEach(function(el) {
        el.addEventListener('blur', function() {
          const id = parseInt(this.getAttribute('data-index'));
          const field = this.getAttribute('data-field');
          const value = this.textContent.trim();
          const student = studentsRoster.find(function(s) { return s.id === id; });
          if(student) {
            student[field] = value;
            if(field === 'dob') renderTableRoster();
          }
        });
      });
      
      document.querySelectorAll('#table-body-roster .gender-select').forEach(function(el) {
        el.addEventListener('change', function() {
          const id = parseInt(this.getAttribute('data-index'));
          const student = studentsRoster.find(function(s) { return s.id === id; });
          if(student) {
            student.gender = this.value;
            updateSummaryRoster();
          }
        });
      });
      
      document.querySelectorAll('#table-body-roster input[type="checkbox"]').forEach(function(el) {
        el.addEventListener('change', function() {
          const id = parseInt(this.getAttribute('data-index'));
          const field = this.getAttribute('data-field');
          const student = studentsRoster.find(function(s) { return s.id === id; });
          if(student) {
            student[field] = this.checked;
          }
        });
      });
    }

    function updateSummaryRoster() {
      const filtered = document.getElementById('class-select-roster').value ? 
        studentsRoster.filter(function(s) { return s.class === document.getElementById('class-select-roster').value; }) : 
        studentsRoster;
      
      const total = filtered.length;
      const totalFemale = filtered.filter(function(s) { return s.gender === 'ស្រី'; }).length;
      
      document.getElementById('sum-total-roster').textContent = total;
      document.getElementById('sum-total-female-roster').textContent = totalFemale;
      
      const ageGroups = {};
      filtered.forEach(function(s) {
        const age = calculateAge(s.dob);
        if(age && age >= 3 && age <= 12) {
          if(!ageGroups[age]) {
            ageGroups[age] = { total: 0, female: 0 };
          }
          ageGroups[age].total++;
          if(s.gender === 'ស្រី') {
            ageGroups[age].female++;
          }
        }
      });
      
      const ages = Object.keys(ageGroups).map(Number).sort(function(a, b) { return a - b; });
      const itemsPerColumn = Math.ceil(ages.length / 3);
      
      let col1 = '<div class="age-column">';
      let col2 = '<div class="age-column">';
      let col3 = '<div class="age-column">';
      
      ages.forEach(function(age, idx) {
        const line = '<div>អាយុ ' + age + ' ឆ្នាំ សរុបចំនួន <strong>' + ageGroups[age].total + '</strong> នាក់ ស្រី <strong>' + ageGroups[age].female + '</strong> នាក់</div>';
        if(idx < itemsPerColumn) col1 += line;
        else if(idx < itemsPerColumn * 2) col2 += line;
        else col3 += line;
      });
      
      document.getElementById('age-breakdown-roster').innerHTML = col1 + '</div>' + col2 + '</div>' + col3 + '</div>';
    }

    function addNewStudentRoster() {
      const className = document.getElementById('class-select-roster').value || '1A';
      studentsRoster.push({
        id: studentIDCounterRoster++,
        studentId: '',
        name: '',
        class: className,
        gender: 'ប្រុស',
        dob: '',
        newStudent: false,
        repeatStudent: false,
        fatherOrphan: false,
        motherOrphan: false,
        bothOrphan: false,
        disabled: false,
        poor: false
      });
      renderTableRoster();
    }

    function deleteStudentRoster(id) {
      if(confirm('តើអ្នកប្រាកដចង់លុបសិស្សនេះ?')) {
        studentsRoster = studentsRoster.filter(function(s) { return s.id !== id; });
        renderTableRoster();
      }
    }

    function exportCSVRoster() {
      const header = 'StudentId,Name,Class,Gender,Dob,NewStudent,RepeatStudent,FatherOrphan,MotherOrphan,BothOrphan,Disabled,Poor\n';
      let rows = [header];
      studentsRoster.forEach(function(s) {
        rows.push([
          '"' + (s.studentId || '') + '"',
          '"' + s.name + '"',
          s.class,
          s.gender,
          s.dob,
          s.newStudent ? '1' : '0',
          s.repeatStudent ? '1' : '0',
          s.fatherOrphan ? '1' : '0',
          s.motherOrphan ? '1' : '0',
          s.bothOrphan ? '1' : '0',
          s.disabled ? '1' : '0',
          s.poor ? '1' : '0'
        ].join(','));
      });
      const csv = '\uFEFF' + rows.join('\n');
      const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'បញ្ជីសិស្ស_' + new Date().toISOString().split('T')[0] + '.csv';
      a.click();
    }

    function clearTableRoster() {
      if(confirm('តើអ្នកប្រាកដចង់លុបទិន្នន័យសិស្សទាំងអស់?')) {
        studentsRoster = [];
        studentIDCounterRoster = 0;
        renderTableRoster();
      }
    }

    document.getElementById('import-input-roster').addEventListener('change', function(e) {
      const file = e.target.files[0];
      if(!file) return;
      
      if (typeof Papa === 'undefined') {
        alert('មិនអាចនាំចូល CSV បានទេ។ សូមផ្ទុកទំព័រម្តងទៀត។');
        return;
      }
      
      const reader = new FileReader();
      reader.onload = function(event) {
        Papa.parse(event.target.result, {
          header: true,
          skipEmptyLines: true,
          complete: function(results) {
            results.data.forEach(function(row) {
              studentsRoster.push({
                id: studentIDCounterRoster++,
                studentId: row['StudentId'] || row['អត្តលេខ'] || '',
                name: row['Name'] || row['គោត្តនាម-នាម'] || row['គោត្តនាម - នាម'] || '',
                class: row['Class'] || row['ថ្នាក់'] || '1A',
                gender: row['Gender'] || row['ភេទ'] || 'ប្រុស',
                dob: row['Dob'] || row['DOB'] || row['ថ្ងៃខែឆ្នាំកំណើត'] || '',
                newStudent: (row['NewStudent'] || row['សិស្សថ្មី'] || '0') === '1',
                repeatStudent: (row['RepeatStudent'] || row['សិស្សត្រួត'] || '0') === '1',
                fatherOrphan: (row['FatherOrphan'] || row['កំព្រាឳពុក'] || '0') === '1',
                motherOrphan: (row['MotherOrphan'] || row['កំព្រាម្ដាយ'] || '0') === '1',
                bothOrphan: (row['BothOrphan'] || row['កំព្រាឳពុកម្ដាយ'] || '0') === '1',
                disabled: (row['Disabled'] || row['ពិការ'] || '0') === '1',
                poor: (row['Poor'] || row['ក្រីក្រ'] || '0') === '1'
              });
            });
            renderTableRoster();
            e.target.value = '';
            alert('បាននាំចូលទិន្នន័យសិស្ស ' + results.data.length + ' នាក់!');
          }
        });
      };
      reader.readAsText(file, 'UTF-8');
    });

    document.getElementById('class-select-roster').addEventListener('change', renderTableRoster);

    function getOverallGrade(avg) {
      if(avg >= 90) return 'A';
      if(avg >= 80) return 'B';
      if(avg >= 70) return 'C';
      if(avg >= 60) return 'D';
      if(avg >= 50) return 'E';
      return 'F';
    }

    function renderTableScores() {
      const filterMonth = document.getElementById('month-select').value;
      const filterClass = document.getElementById('class-select-scores').value;
      
      document.getElementById('show-month').textContent = filterMonth || 'ខែទាំងអស់';
      document.getElementById('show-class-scores').textContent = filterClass || 'ទាំងអស់';
      
      const tbody = document.getElementById('table-body-scores');
      tbody.innerHTML = '';
      
      let filtered = studentsScores;
      if(filterMonth) filtered = filtered.filter(function(s) { return s.month === filterMonth; });
      if(filterClass) filtered = filtered.filter(function(s) { return s.class === filterClass; });
      
      filtered.forEach(function(s, idx) {
        const scores = [
          s.khmerListen || 0, s.khmerWrite || 0, s.khmerRead || 0, s.khmerSpeak || 0,
          s.mathNum || 0, s.mathMeasure || 0, s.mathGeo || 0, s.mathAlg || 0, s.mathStat || 0,
          s.science || 0, s.social || 0,
          s.artGeo || 0, s.pe || 0, s.health || 0,
          s.life || 0, s.foreign || 0
        ];
        const total = scores.reduce(function(a, b) { return a + b; }, 0);
        const avg = total / scores.length;
        const grade = getOverallGrade(avg);
        const age = calculateAge(s.dob);
        
        const tr = document.createElement('tr');
        tr.innerHTML = '<td>' + (idx + 1) + '</td>' +
          '<td contenteditable="true" class="editable" data-field="studentId" data-id="' + s.id + '">' + (s.studentId || '') + '</td>' +
          '<td contenteditable="true" class="editable align-left" data-field="name" data-id="' + s.id + '">' + s.name + '</td>' +
          '<td class="hide-on-print" contenteditable="true" class="editable" data-field="class" data-id="' + s.id + '">' + s.class + '</td>' +
          '<td><select class="gender-select" data-field="gender" data-id="' + s.id + '">' +
          '<option value="ប្រុស"' + (s.gender === 'ប្រុស' ? ' selected' : '') + '>ប្រុស</option>' +
          '<option value="ស្រី"' + (s.gender === 'ស្រី' ? ' selected' : '') + '>ស្រី</option></select></td>' +
          '<td contenteditable="true" class="editable" data-field="dob" data-id="' + s.id + '">' + s.dob + '</td>' +
          '<td>' + age + '</td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.khmerListen || '') + '" data-field="khmerListen" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.khmerWrite || '') + '" data-field="khmerWrite" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.khmerRead || '') + '" data-field="khmerRead" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.khmerSpeak || '') + '" data-field="khmerSpeak" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.mathNum || '') + '" data-field="mathNum" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.mathMeasure || '') + '" data-field="mathMeasure" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.mathGeo || '') + '" data-field="mathGeo" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.mathAlg || '') + '" data-field="mathAlg" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.mathStat || '') + '" data-field="mathStat" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.science || '') + '" data-field="science" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.social || '') + '" data-field="social" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.artGeo || '') + '" data-field="artGeo" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.pe || '') + '" data-field="pe" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.health || '') + '" data-field="health" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.life || '') + '" data-field="life" data-id="' + s.id + '"></td>' +
          '<td class="hide-score-inputs"><input type="number" min="0" max="100" value="' + (s.foreign || '') + '" data-field="foreign" data-id="' + s.id + '"></td>' +
          '<td><strong>' + total.toFixed(0) + '</strong></td>' +
          '<td><strong>' + avg.toFixed(1) + '</strong></td>' +
          '<td>' + (idx + 1) + '</td>' +
          '<td>' + grade + '</td>' +
          '<td class="row-actions"><button onclick="deleteStudentScores(' + s.id + ')">❌</button></td>';
        tbody.appendChild(tr);
      });
      
      attachScoresListeners();
      updateStatisticsScores(filtered);
    }

    function attachScoresListeners() {
      document.querySelectorAll('#table-body-scores .editable').forEach(function(el) {
        el.addEventListener('blur', function() {
          const id = parseInt(this.getAttribute('data-id'));
          const field = this.getAttribute('data-field');
          const value = this.textContent.trim();
          const student = studentsScores.find(function(s) { return s.id === id; });
          if(student) {
            student[field] = value;
            if(field === 'dob') renderTableScores();
          }
        });
      });
      
      document.querySelectorAll('#table-body-scores .gender-select').forEach(function(el) {
        el.addEventListener('change', function() {
          const id = parseInt(this.getAttribute('data-id'));
          const student = studentsScores.find(function(s) { return s.id === id; });
          if(student) {
            student.gender = this.value;
            renderTableScores();
          }
        });
      });
      
      document.querySelectorAll('#table-body-scores input[type="number"]').forEach(function(el) {
        el.addEventListener('input', function() {
          const id = parseInt(this.getAttribute('data-id'));
          const field = this.getAttribute('data-field');
          const value = parseFloat(this.value) || 0;
          const student = studentsScores.find(function(s) { return s.id === id; });
          if(student) {
            student[field] = value;
            renderTableScores();
          }
        });
      });
    }

    function updateStatisticsScores(filtered) {
      const total = filtered.length;
      const totalFemale = filtered.filter(function(s) { return s.gender === 'ស្រី'; }).length;
      
      document.getElementById('sum-total-scores').textContent = total;
      document.getElementById('sum-female-scores').textContent = totalFemale;
      
      let gradeA = 0, gradeB = 0, gradeC = 0, gradeD = 0, gradeE = 0, gradeF = 0;
      let gradeAF = 0, gradeBF = 0, gradeCF = 0, gradeDF = 0, gradeEF = 0, gradeFF = 0;
      
      filtered.forEach(function(s) {
        const scores = [
          s.khmerListen || 0, s.khmerWrite || 0, s.khmerRead || 0, s.khmerSpeak || 0,
          s.mathNum || 0, s.mathMeasure || 0, s.mathGeo || 0, s.mathAlg || 0, s.mathStat || 0,
          s.science || 0, s.social || 0,
          s.artGeo || 0, s.pe || 0, s.health || 0,
          s.life || 0, s.foreign || 0
        ];
        const total = scores.reduce(function(a, b) { return a + b; }, 0);
        const avg = total / scores.length;
        const grade = getOverallGrade(avg);
        const isFemale = s.gender === 'ស្រី';
        
        if(grade === 'A') { gradeA++; if(isFemale) gradeAF++; }
        else if(grade === 'B') { gradeB++; if(isFemale) gradeBF++; }
        else if(grade === 'C') { gradeC++; if(isFemale) gradeCF++; }
        else if(grade === 'D') { gradeD++; if(isFemale) gradeDF++; }
        else if(grade === 'E') { gradeE++; if(isFemale) gradeEF++; }
        else { gradeF++; if(isFemale) gradeFF++; }
      });
      
      document.getElementById('grade-a').textContent = gradeA;
      document.getElementById('grade-a-f').textContent = gradeAF;
      document.getElementById('grade-b').textContent = gradeB;
      document.getElementById('grade-b-f').textContent = gradeBF;
      document.getElementById('grade-c').textContent = gradeC;
      document.getElementById('grade-c-f').textContent = gradeCF;
      document.getElementById('grade-d').textContent = gradeD;
      document.getElementById('grade-d-f').textContent = gradeDF;
      document.getElementById('grade-e').textContent = gradeE;
      document.getElementById('grade-e-f').textContent = gradeEF;
      document.getElementById('grade-f').textContent = gradeF;
      document.getElementById('grade-f-f').textContent = gradeFF;
    }

    function addNewStudentScores() {
      const className = document.getElementById('class-select-scores').value || '1A';
      const month = document.getElementById('month-select').value || 'ធ្នូ';
      studentsScores.push({
        id: studentIDCounterScores++,
        studentId: '',
        name: '',
        class: className,
        month: month,
        gender: 'ប្រុស',
        dob: '',
        khmerListen: 0, khmerWrite: 0, khmerRead: 0, khmerSpeak: 0,
        mathNum: 0, mathMeasure: 0, mathGeo: 0, mathAlg: 0, mathStat: 0,
        science: 0, social: 0,
        artGeo: 0, pe: 0, health: 0,
        life: 0, foreign: 0
      });
      renderTableScores();
    }

    function deleteStudentScores(id) {
      if(confirm('តើអ្នកប្រាកដចង់លុបសិស្សនេះ?')) {
        studentsScores = studentsScores.filter(function(s) { return s.id !== id; });
        renderTableScores();
      }
    }

    function exportCSVScores() {
      const header = 'StudentId,Name,Class,Month,Gender,DOB,KhmerListen,KhmerWrite,KhmerRead,KhmerSpeak,MathNum,MathMeasure,MathGeo,MathAlg,MathStat,Science,Social,ArtGeo,PE,Health,Life,Foreign\n';
      let rows = [header];
      studentsScores.forEach(function(s) {
        rows.push([
          '"' + (s.studentId || '') + '"',
          '"' + s.name + '"',
          s.class, s.month, s.gender, s.dob,
          s.khmerListen || 0, s.khmerWrite || 0, s.khmerRead || 0, s.khmerSpeak || 0,
          s.mathNum || 0, s.mathMeasure || 0, s.mathGeo || 0, s.mathAlg || 0, s.mathStat || 0,
          s.science || 0, s.social || 0,
          s.artGeo || 0, s.pe || 0, s.health || 0,
          s.life || 0, s.foreign || 0
        ].join(','));
      });
      const csv = '\uFEFF' + rows.join('\n');
      const blob = new Blob([csv], {type:'text/csv;charset=utf-8;'});
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = 'លទ្ធផលសិក្សា_' + new Date().toISOString().split('T')[0] + '.csv';
      a.click();
    }

    function clearTableScores() {
      if(confirm('តើអ្នកប្រាកដចង់លុបទិន្នន័យសិស្សទាំងអស់?')) {
        studentsScores = [];
        studentIDCounterScores = 0;
        renderTableScores();
      }
    }

    document.getElementById('import-input-scores').addEventListener('change', function(e) {
      const file = e.target.files[0];
      if(!file) return;
      
      if (typeof Papa === 'undefined') {
        alert('មិនអាចនាំចូល CSV បានទេ។ សូមផ្ទុកទំព័រម្តងទៀត។');
        return;
      }
      
      const reader = new FileReader();
      reader.onload = function(event) {
        Papa.parse(event.target.result, {
          header: true,
          skipEmptyLines: true,
          complete: function(results) {
            results.data.forEach(function(row) {
              studentsScores.push({
                id: studentIDCounterScores++,
                studentId: row['StudentId'] || row['អត្តលេខ'] || '',
                name: row['Name'] || row['គោត្តនាម-នាម'] || '',
                class: row['Class'] || row['ថ្នាក់'] || '1A',
                month: row['Month'] || row['ខែ'] || 'ធ្នូ',
                gender: row['Gender'] || row['ភេទ'] || 'ប្រុស',
                dob: row['DOB'] || row['ថ្ងៃខែឆ្នាំកំណើត'] || '',
                khmerListen: parseFloat(row['KhmerListen'] || row['សមត្ថភាពស្ដប់'] || 0),
                khmerWrite: parseFloat(row['KhmerWrite'] || row['សមត្ថភាពសរសេរ'] || 0),
                khmerRead: parseFloat(row['KhmerRead'] || row['សមត្ថភាពអាន'] || 0),
                khmerSpeak: parseFloat(row['KhmerSpeak'] || row['សមត្ថភាពនិយាយ'] || 0),
                mathNum: parseFloat(row['MathNum'] || row['ចំនួន'] || 0),
                mathMeasure: parseFloat(row['MathMeasure'] || row['រង្វាស់រង្វាល់'] || 0),
                mathGeo: parseFloat(row['MathGeo'] || row['ធរណីមាត្រ'] || 0),
                mathAlg: parseFloat(row['MathAlg'] || row['ពីជគណិត'] || 0),
                mathStat: parseFloat(row['MathStat'] || row['ស្ថិតិ'] || 0),
                science: parseFloat(row['Science'] || row['វិទ្យាសាស្ត្រ'] || 0),
                social: parseFloat(row['Social'] || row['សិក្សាសង្គម'] || 0),
                artGeo: parseFloat(row['ArtGeo'] || row['គេហវិទ្យា-អប់រំសិល្បៈ'] || 0),
                pe: parseFloat(row['PE'] || row['អប់រំកាយ-កីឡា'] || 0),
                health: parseFloat(row['Health'] || row['សុខភាព-អនាម័យ'] || 0),
                life: parseFloat(row['Life'] || row['អប់រំបំណិនជីវិត'] || 0),
                foreign: parseFloat(row['Foreign'] || row['ភាសាបរទេស'] || 0)
              });
            });
            renderTableScores();
            e.target.value = '';
            alert('បាននាំចូលទិន្នន័យសិស្ស ' + results.data.length + ' នាក់!');
          }
        });
      };
      reader.readAsText(file, 'UTF-8');
    });

    document.getElementById('month-select').addEventListener('change', renderTableScores);
    document.getElementById('class-select-scores').addEventListener('change', renderTableScores);

    function saveToLocalStorage() {
      localStorage.setItem('studentsRoster', JSON.stringify(studentsRoster));
      localStorage.setItem('studentIDCounterRoster', studentIDCounterRoster);
      localStorage.setItem('studentsScores', JSON.stringify(studentsScores));
      localStorage.setItem('studentIDCounterScores', studentIDCounterScores);
    }

    function loadFromLocalStorage() {
      const savedRoster = localStorage.getItem('studentsRoster');
      const savedScores = localStorage.getItem('studentsScores');
      
      if(savedRoster) {
        studentsRoster = JSON.parse(savedRoster);
        studentIDCounterRoster = parseInt(localStorage.getItem('studentIDCounterRoster')) || studentsRoster.length;
      }
      
      if(savedScores) {
        studentsScores = JSON.parse(savedScores);
        studentIDCounterScores = parseInt(localStorage.getItem('studentIDCounterScores')) || studentsScores.length;
      }
      
      if(savedRoster || savedScores) {
        renderTableRoster();
        renderTableScores();
        return true;
      }
      return false;
    }

    setInterval(saveToLocalStorage, 30000);
    window.addEventListener('beforeunload', saveToLocalStorage);

    function loadDemoData() {
      const hasData = localStorage.getItem('studentsRoster') || localStorage.getItem('studentsScores');
      
      if(hasData && confirm('រកឃើញទិន្នន័យពីមុន។ តើចង់ផ្ទុកវាទេ?')) {
        loadFromLocalStorage();
      } else {
        studentsRoster = [
          {
            id: studentIDCounterRoster++,
            studentId: '0001',
            name: 'សុខ សំអឿន',
            class: '1A',
            gender: 'ប្រុស',
            dob: '15/03/2019',
            newStudent: true,
            repeatStudent: false,
            fatherOrphan: false,
            motherOrphan: false,
            bothOrphan: false,
            disabled: false,
            poor: false
          },
          {
            id: studentIDCounterRoster++,
            studentId: '0002',
            name: 'ម៉ៅ សុផាន',
            class: '1A',
            gender: 'ស្រី',
            dob: '20/05/2019',
            newStudent: true,
            repeatStudent: false,
            fatherOrphan: false,
            motherOrphan: true,
            bothOrphan: false,
            disabled: false,
            poor: true
          },
          {
            id: studentIDCounterRoster++,
            studentId: '0003',
            name: 'ចាន់ សុភា',
            class: '1A',
            gender: 'ស្រី',
            dob: '10/08/2019',
            newStudent: false,
            repeatStudent: false,
            fatherOrphan: false,
            motherOrphan: false,
            bothOrphan: false,
            disabled: false,
            poor: false
          }
        ];

        studentsScores = [
          {
            id: studentIDCounterScores++,
            studentId: '0001',
            name: 'សុខ សំអឿន',
            class: '1A',
            month: 'ធ្នូ',
            gender: 'ប្រុស',
            dob: '15/03/2019',
            khmerListen: 85, khmerWrite: 80, khmerRead: 88, khmerSpeak: 82,
            mathNum: 90, mathMeasure: 85, mathGeo: 87, mathAlg: 83, mathStat: 86,
            science: 92, social: 88,
            artGeo: 85, pe: 90, health: 88,
            life: 86, foreign: 84
          },
          {
            id: studentIDCounterScores++,
            studentId: '0002',
            name: 'ម៉ៅ សុផាន',
            class: '1A',
            month: 'ធ្នូ',
            gender: 'ស្រី',
            dob: '20/05/2019',
            khmerListen: 78, khmerWrite: 75, khmerRead: 80, khmerSpeak: 77,
            mathNum: 82, mathMeasure: 80, mathGeo: 78, mathAlg: 76, mathStat: 79,
            science: 85, social: 80,
            artGeo: 82, pe: 85, health: 83,
            life: 81, foreign: 79
          },
          {
            id: studentIDCounterScores++,
            studentId: '0003',
            name: 'ចាន់ សុភា',
            class: '1A',
            month: 'ធ្នូ',
            gender: 'ស្រី',
            dob: '10/08/2019',
            khmerListen: 95, khmerWrite: 92, khmerRead: 96, khmerSpeak: 94,
            mathNum: 98, mathMeasure: 95, mathGeo: 97, mathAlg: 93, mathStat: 96,
            science: 97, social: 96,
            artGeo: 95, pe: 98, health: 96,
            life: 94, foreign: 95
          }
        ];

        renderTableRoster();
        renderTableScores();
      }
    }

    window.addEventListener('load', function() {
      setTimeout(loadDemoData, 500);
    });
  </script>

</body>
</html>
