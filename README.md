<h1>Carbon Footprint &amp; ESG Compliance Workbench in SAP ABAP (S/4HANA)</h1>

<p>I built an end-to-end <strong>Enterprise Carbon Footprint &amp; ESG Sustainability Compliance Workbench</strong> (<code>ZR_CARBON_COMPLIANCE_COCKPIT</code>, T-Code <code>ZR_COCKPIT</code>) from scratch on SAP S/4HANA to track batch-level CO2 emissions, calculate multi-currency carbon surcharges, resolve exceptions in an interactive OO-ALV cockpit, post FI accounting documents using a dual <strong>BAPI + BDC</strong> engine, and issue PDF compliance certificates via Smart Forms and <code>CL_BCS</code> email.</p>

<p>
  <strong>🎬 Working Demo Video:</strong>
  <a href="./final_sap_abap_demo.mp4">Watch End-to-End SAP GUI Demo (final_sap_abap_demo.mp4)</a>
  &nbsp;|&nbsp;
  <strong>📊 Sample Excel Input:</strong>
  <a href="./Carbon_Upload_12_Records.xlsx">Carbon_Upload_12_Records.xlsx</a>
</p>

<hr>

<h3>📋 Requirement Overview:</h3>
<ul>
  <li>Track manufacturing batch CO2 emissions against legal thresholds in custom transparent table <b>ZMAT_CARBON_LOG</b></li>
  <li>Support both <b>S/4HANA database filtering</b> and <b>local Excel file ingestion</b> (<code>.xlsx</code>/<code>.xls</code>) with header-row toggle</li>
  <li>Provide an interactive <b>Module Pool Screen (0100)</b> with a live KPI summary subscreen (<b>0101</b>) and an editable <b>OO-ALV Grid</b></li>
  <li>Calculate excess emissions and dynamic carbon surcharge tax across currencies (<b>INR, AED, EUR, USD</b>) via a custom Function Module</li>
  <li>Post financial carbon surcharge accruals into S/4HANA FI without hardcoded Company Codes or G/L accounts using <b>BAPI_ACC_DOCUMENT_POST</b> or an automated <b>FB01 BDC</b> fallback (Modes <b>A / E / N</b>)</li>
  <li>Generate a branded <b>Smart Form Compliance Passport (ZSF_CARBON_PASSPORT)</b> for LP01 Print Preview and silent OTF-to-PDF email dispatch via <b>CL_BCS</b></li>
  <li>Provide a read-only <b>Audit History</b> mode using <code>REUSE_ALV_GRID_DISPLAY</code> with double-click drilldown to <code>MM03</code></li>
</ul>

<hr>

<h3>🔍 Key Features:</h3>

<h4>1) Dynamic Selection Screen &amp; Custom F4 Helps</h4>
<ul>
  <li><b>Processing Modes:</b> Radio buttons for <i>Load from S/4HANA Database</i> (<code>P_DB</code>), <i>Upload Local Excel File</i> (<code>P_FILE</code>), and <i>Audit History Logs</i> (<code>P_HIST</code>) using <code>USER-COMMAND</code></li>
  <li><b>Live Field Hiding:</b> Uses <code>MODIF ID</code> groups and <code>LOOP AT SCREEN</code> with <code>screen-active = '0'</code> to completely hide irrelevant DB criteria, Excel file inputs, email recipients, or BDC modes</li>
  <li><b>8 Custom F4 Dialogs:</b> Desktop file picker (<code>cl_gui_frontend_services=&gt;file_open_dialog</code>), ALV variant F4 (<code>REUSE_ALV_VARIANT_F4</code>), and <code>F4IF_INT_TABLE_VALUE_REQUEST</code> for Batch, Material, and Plant (Low &amp; High)</li>
</ul>

<h4>2) Module Pool Cockpit (Screen 0100 + Subscreen 0101) &amp; Editable OO-ALV</h4>
<ul>
  <li><b>Live KPI Subscreen (0101):</b> Computes Total Batches, Total CO2 (KG), Total Surcharge Tax, and Currency on every PBO cycle using ABAP <code>REDUCE #</code></li>
  <li><b>Context-Aware Toolbar (<code>STATUS_0100</code>):</b> Uses <code>SET PF-STATUS 'STATUS_0100' EXCLUDING lt_exclude</code> to hide <code>POST_BDC</code> when BAPI is chosen (and hide <code>POST_BAPI</code> when BDC is chosen)</li>
  <li><b>Interactive <code>CL_GUI_ALV_GRID</code>:</b> Hosted inside <code>CL_GUI_CUSTOM_CONTAINER</code> (<code>CC_ALV</code>) with traffic-light row/cell highlights (Yellow = <code>NEW</code>, Green = <code>SIMU</code>, Red = <code>ERR</code>), editable <code>TAX_AMT</code> cells, and PAI <code>check_changed_data()</code> flushing before posting</li>
</ul>

<h4>3) Modular Multi-Currency Carbon Tax Engine</h4>
<ul>
  <li><b>Function Module (<code>ZFM_CALCULATE_CARBON_TAX</code>):</b> Encapsulated in Function Group <code>ZFG_CARBON</code>; flags compliant rows as <code>SIMU</code> and breached rows as <code>ERR</code></li>
  <li><b>Dynamic Currency Rates via <code>SWITCH #</code>:</b> <code>INR</code> (6.50/kg, default), <code>AED</code> (0.30/kg), <code>EUR</code> (0.075/kg), and <code>USD</code> (0.080/kg)</li>
</ul>

<h4>4) Zero-Hardcoded Dual FI Posting Engine (BAPI + BDC Fallback)</h4>
<ul>
  <li><b>Dynamic Master Data Resolution:</b> Derives Company Code from Plant via <code>T001W</code> &rarr; <code>T001K</code>, selects direct-postable Expense &amp; Payable G/L accounts from <code>SKB1</code> (<code>MITKZ = space</code>, <code>XINTB = space</code>, <code>MWSKZ = space</code>), and fetches Document Type <code>SA</code> from <code>T003</code></li>
  <li><b>BAPI Path (<code>POST_BAPI</code>):</b> Populates <code>BAPIACHE09</code> (<code>RFBU</code>), <code>BAPIACGL09</code>, and balanced <code>BAPIACCR09</code> debit/credit lines, calls <code>BAPI_ACC_DOCUMENT_POST</code>, enforces strict LUW with <code>BAPI_TRANSACTION_COMMIT (WAIT = 'X')</code> or <code>BAPI_TRANSACTION_ROLLBACK</code>, and persists <code>DOC_NO</code></li>
  <li><b>BDC Path (<code>POST_BDC</code>):</b> Executes <code>CALL TRANSACTION 'FB01'</code> across <code>SAPMF05A</code> (<code>0100</code>/<code>0300</code>) and S/4HANA Coding Block popup <code>SAPLKACB</code> (<code>0002</code>) with user-selected mode (<code>A</code>/<code>E</code>/<code>N</code>), synchronous update (<code>S</code>), and captures the created FI Document Number from system message <code>F5 312</code></li>
  <li><b>Concurrency Safety:</b> Protects DB updates and dual posting runs with Enqueue/Dequeue write locks via <code>ENQUEUE_EZ_CARBON_LOCK</code> / <code>DEQUEUE_EZ_CARBON_LOCK</code></li>
</ul>

<h4>5) Smart Form Compliance Passport &amp; <code>CL_BCS</code> Email Dispatch</h4>
<ul>
  <li><b>Interactive Print Preview (<code>GEN_PDF</code>):</b> Calls <code>ZSF_CARBON_PASSPORT</code> dynamically via <code>SSF_FUNCTION_MODULE_NAME</code> on output device <code>LP01</code></li>
  <li><b>Silent Email PDF Attachment (<code>SEND_EMAIL</code>):</b> Runs Smart Form in OTF mode with <code>no_dialog = 'X'</code> and <code>user_settings = space</code> to suppress SU01 printer popups, converts OTF to binary PDF via <code>CONVERT_OTF</code> + <code>cl_bcs_convert=&gt;xstring_to_solix</code>, attaches <code>CarbonPassport.pdf</code>, and dispatches to <code>s_email</code> recipients via <code>CL_BCS</code> (<code>/nSOST</code>)</li>
</ul>

<hr>

<h3>🛠️ How I Implemented It:</h3>
<ol>
  <li><b>Data Dictionary &amp; Message Class (SE11 / SE91):</b> Created 12 custom Domains (including fixed-value domain <code>ZD_CARBON_STATUS</code>: <code>NEW</code>, <code>SIMU</code>, <code>POST</code>, <code>ERR</code> and value tables <code>MARA</code>, <code>T001W</code>, <code>T006</code>, <code>TCURC</code>), 13 custom Data Elements, transparent table <b>ZMAT_CARBON_LOG</b> with Currency/Quantity reference links, Lock Object <b>EZ_CARBON_LOCK</b>, and Message Class <b>ZMC_CARBON</b> (messages <code>000</code>–<code>006</code>)</li>
  <li><b>Function Module (SE37):</b> Created Function Group <code>ZFG_CARBON</code> and <a href="./ZFM_CALCULATE_CARBON_TAX"><code>ZFM_CALCULATE_CARBON_TAX</code></a> for multi-currency excess CO2 and surcharge calculation</li>
  <li><b>Modular Report Program (SE38 / SE80):</b> Built main driver <a href="./ZR_CARBON_COMPLIANCE_COCKPIT"><code>ZR_CARBON_COMPLIANCE_COCKPIT</code></a> (T-Code <code>ZR_COCKPIT</code> in <code>SE93</code>) split into 6 includes:
    <ul>
      <li><a href="./ZR_CARBON_COCKPIT_TOP"><code>ZR_CARBON_COCKPIT_TOP</code></a> – Types (<code>ty_carbon_display</code> with <code>cell_color</code> &amp; <code>cell_style</code>), constants, ALV/KPI globals</li>
      <li><a href="./zr_carbon_cockpit_scr"><code>zr_carbon_cockpit_scr</code></a> – Selection screen blocks, radio buttons, checkboxes, select-options, layout variant</li>
      <li><a href="./zr_carbon_cockpit_evt"><code>zr_carbon_cockpit_evt</code></a> – <code>INITIALIZATION</code>, dynamic <code>AT SELECTION-SCREEN OUTPUT</code>, and F4 value requests</li>
      <li><a href="./zr_carbon_cockpit_f01"><code>zr_carbon_cockpit_f01</code></a> – Subroutines for DB fetch, Excel upload, tax recalculation, BAPI posting, FB01 BDC, Smart Form OTF/PDF, <code>CL_BCS</code> email, and <code>REUSE_ALV</code> drilldown</li>
      <li><a href="./zr_carbon_cockpit_o01"><code>zr_carbon_cockpit_o01</code></a> – Screen 0100 PBO modules (<code>STATUS_0100</code>, KPI <code>REDUCE</code> totals, <code>DISPLAY_ALV_0100</code>)</li>
      <li><a href="./zr_carbon_cockpit_i01"><code>zr_carbon_cockpit_i01</code></a> – Screen 0100 PAI command handler (<code>USER_COMMAND_0100</code>)</li>
    </ul>
  </li>
  <li><b>Dialog Screens &amp; GUI Status (SE51 / SE41):</b> Designed Screen <a href="./100"><code>0100</code></a> (hosting Subscreen Area <code>SUB_HEADER</code> and Custom Container <code>CC_ALV</code>), KPI Subscreen <a href="./101"><code>0101</code></a>, GUI Status <code>STATUS_0100</code>, and maintained Text Symbols <code>001</code>–<code>046</code></li>
  <li><b>Smart Form &amp; Branding (SE78 / SMARTFORMS):</b> Uploaded SE78 color bitmap logo <a href="./YB.bmp"><code>YB.bmp</code></a> (<code>ZYBLOGO</code>) and built <a href="./zsf_carbon_passport.xml"><code>zsf_carbon_passport.xml</code></a> (<code>ZSF_CARBON_PASSPORT</code>) with 5 windows (<code>LOGO</code>, <code>ADDR_INFO</code>, <code>%WINDOW1</code>, <code>MAIN</code> table with <code>GV_TOT_CO2</code> &amp; <code>GV_TOT_TAX</code> totals, and <code>FOOTER</code>)</li>
</ol>

<hr>

<h3>📁 Repository Artifacts:</h3>
<table>
  <thead>
    <tr>
      <th>File</th>
      <th>SAP Object / Type</th>
      <th>Role in Workbench</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><a href="./ZR_CARBON_COMPLIANCE_COCKPIT"><code>ZR_CARBON_COMPLIANCE_COCKPIT</code></a></td><td>Executable Report (SE38 / SE93: <code>ZR_COCKPIT</code>)</td><td>Main entry point routing DB load, Excel upload, Audit ALV, or Screen 0100</td></tr>
    <tr><td><a href="./ZR_CARBON_COCKPIT_TOP"><code>ZR_CARBON_COCKPIT_TOP</code></a></td><td>Include (TOP)</td><td><code>ty_carbon_display</code>, status/color constants, ALV &amp; Subscreen 0101 globals</td></tr>
    <tr><td><a href="./zr_carbon_cockpit_scr"><code>zr_carbon_cockpit_scr</code></a></td><td>Include (SCR)</td><td>5 selection screen frames with <code>MODIF ID</code> &amp; <code>USER-COMMAND</code> controls</td></tr>
    <tr><td><a href="./zr_carbon_cockpit_evt"><code>zr_carbon_cockpit_evt</code></a></td><td>Include (EVT)</td><td>Dynamic <code>LOOP AT SCREEN</code> hiding/showing &amp; 8 F4 value-help handlers</td></tr>
    <tr><td><a href="./zr_carbon_cockpit_f01"><code>zr_carbon_cockpit_f01</code></a></td><td>Include (F01)</td><td>Core business logic: Excel upload, FM recalc, BAPI, FB01 BDC, Smart Form, <code>CL_BCS</code>, <code>REUSE_ALV</code></td></tr>
    <tr><td><a href="./zr_carbon_cockpit_o01"><code>zr_carbon_cockpit_o01</code></a></td><td>Include (O01)</td><td>Screen 0100 PBO: GUI status exclusion, KPI <code>REDUCE</code> math, OO-ALV initialization</td></tr>
    <tr><td><a href="./zr_carbon_cockpit_i01"><code>zr_carbon_cockpit_i01</code></a></td><td>Include (I01)</td><td>Screen 0100 PAI: <code>check_changed_data()</code> and toolbar action dispatch</td></tr>
    <tr><td><a href="./ZFM_CALCULATE_CARBON_TAX"><code>ZFM_CALCULATE_CARBON_TAX</code></a></td><td>Function Module (SE37 / <code>ZFG_CARBON</code>)</td><td>Multi-currency CO2 excess and carbon tax rate calculator</td></tr>
    <tr><td><a href="./100"><code>100</code></a></td><td>Screen Dynpro (SE51)</td><td>Main workbench screen layout &amp; flow logic (<code>SUB_HEADER</code> + <code>CC_ALV</code>)</td></tr>
    <tr><td><a href="./101"><code>101</code></a></td><td>Subscreen Dynpro (SE51)</td><td>KPI summary banner fields (<code>GV_TOTAL_RECORDS</code>, <code>GV_TOTAL_CO2</code>, <code>GV_TOTAL_TAX</code>, <code>GV_KPI_WAERS</code>)</td></tr>
    <tr><td><a href="./zsf_carbon_passport.xml"><code>zsf_carbon_passport.xml</code></a></td><td>Smart Form Export (SMARTFORMS)</td><td><code>ZSF_CARBON_PASSPORT</code> layout, table loop, and footer totals</td></tr>
    <tr><td><a href="./YB.bmp"><code>YB.bmp</code></a></td><td>SE78 Graphic (BMAP)</td><td>150&times;100 color logo rendered in Smart Form header window</td></tr>
    <tr><td><a href="./Carbon_Upload_12_Records.xlsx"><code>Carbon_Upload_12_Records.xlsx</code></a></td><td>Test Input Workbook</td><td>12 sample material batches (4 compliant, 8 exceeded) in <code>EUR</code></td></tr>
    <tr><td><a href="./final_sap_abap_demo.mp4"><code>final_sap_abap_demo.mp4</code></a></td><td>SAP GUI Screen Recording</td><td>End-to-end execution video across Excel upload, OO-ALV, posting, PDF &amp; email</td></tr>
  </tbody>
</table>

<hr>

<h3>🔍 T-Codes Used:</h3>
<ul>
  <li><code>SE11</code> – Custom Domains, Data Elements, Transparent Table (<code>ZMAT_CARBON_LOG</code>), Lock Object (<code>EZ_CARBON_LOCK</code>)</li>
  <li><code>SE37</code> – Function Group (<code>ZFG_CARBON</code>) &amp; Function Module (<code>ZFM_CALCULATE_CARBON_TAX</code>)</li>
  <li><code>SE38</code> / <code>SE80</code> – Modular Report Program &amp; Include Structure</li>
  <li><code>SE41</code> – Custom GUI Status (<code>STATUS_0100</code>) &amp; Titlebar (<code>TITLE_0100</code>)</li>
  <li><code>SE51</code> – Screen Painter for Screen <code>0100</code> &amp; Subscreen <code>0101</code></li>
  <li><code>SE78</code> – Smart Form BMAP Logo Upload (<code>ZYBLOGO</code> / <code>YB.bmp</code>)</li>
  <li><code>SE91</code> – Custom Message Class (<code>ZMC_CARBON</code>)</li>
  <li><code>SE93</code> – Custom Report Transaction (<code>ZR_COCKPIT</code>)</li>
  <li><code>SMARTFORMS</code> – Certificate Layout (<code>ZSF_CARBON_PASSPORT</code>)</li>
  <li><code>SHDB</code> / <code>FB01</code> / <code>FB03</code> – BDC Screen Recording, FI Accounting Posting &amp; Document Verification</li>
  <li><code>MM03</code> – Material Master Drilldown from Audit History ALV</li>
  <li><code>SOST</code> – Outbound Email &amp; PDF Attachment Queue Verification</li>
</ul>

<hr>

<h3>📦 Tables &amp; SAP Objects Used:</h3>
<ul>
  <li><b>ZMAT_CARBON_LOG</b> – Custom Carbon Compliance Log Table (14 fields including <code>BATCH_ID</code>, <code>ITEM_NO</code>, <code>MATNR</code>, <code>WERKS</code>, <code>MENGE</code>, <code>MEINS</code>, <code>TOTAL_CO2</code>, <code>CO2_LIMIT</code>, <code>TAX_AMT</code>, <code>WAERS</code>, <code>STATUS</code>, <code>MESSAGE</code>, <code>DOC_NO</code>)</li>
  <li><b>T001W, T001K, T001</b> – Plant-to-Valuation-Area-to-Company-Code Resolution</li>
  <li><b>SKB1, SKA1, T003</b> – Dynamic Direct-Postable G/L Account &amp; Document Type Lookup</li>
  <li><b>ADR6</b> – Email Address Dictionary Reference for <code>SELECT-OPTIONS s_email</code></li>
  <li><b>MARA, T006, TCURC</b> – Value Tables for Material, Unit of Measure, and Currency Domains</li>
  <li><b>Standard BAPIs / Classes / FMs:</b> <code>BAPI_ACC_DOCUMENT_POST</code>, <code>BAPI_TRANSACTION_COMMIT</code>, <code>BAPI_TRANSACTION_ROLLBACK</code>, <code>TEXT_CONVERT_XLS_TO_SAP</code>, <code>F4IF_INT_TABLE_VALUE_REQUEST</code>, <code>REUSE_ALV_GRID_DISPLAY</code>, <code>REUSE_ALV_VARIANT_F4</code>, <code>CL_GUI_CUSTOM_CONTAINER</code>, <code>CL_GUI_ALV_GRID</code>, <code>CL_GUI_FRONTEND_SERVICES</code>, <code>SSF_FUNCTION_MODULE_NAME</code>, <code>CONVERT_OTF</code>, <code>CL_BCS</code>, <code>CL_DOCUMENT_BCS</code>, <code>CL_CAM_ADDRESS_BCS</code>, <code>CL_BCS_CONVERT</code></li>
</ul>

<hr>

<h3>🧪 Sample Dataset &amp; Live Run Verification:</h3>
<ul>
  <li>Uploaded <a href="./Carbon_Upload_12_Records.xlsx"><code>Carbon_Upload_12_Records.xlsx</code></a> containing <b>12 batches</b> across plants <code>1000</code>, <code>1010</code>, <code>1020</code>, and <code>1030</code> (total emissions: <b>8,540.00 KG CO2</b>)</li>
  <li>Recalculation classified <b>4 batches as compliant (<code>SIMU</code>)</b> and <b>8 batches as exceeded (<code>ERR</code>, 2,940.00 KG excess, 235.20 EUR total surcharge)</b></li>
  <li>Verified live FI posting in Company Code <code>1010</code> via both <b>FB01 BDC</b> and <b>BAPI_ACC_DOCUMENT_POST</b>, confirmed in <code>FB03</code>, previewed <code>ZSF_CARBON_PASSPORT</code> in <code>LP01</code>, and verified <code>CarbonPassport.pdf</code> delivery in <code>/nSOST</code></li>
</ul>

<hr>

<h3>🚀 Key Learnings:</h3>
<ul>
  <li>Applying modern ABAP 7.40+ syntax (<code>@DATA(...)</code>, <code>@host</code> Open SQL, <code>VALUE #</code>, <code>COND #</code>, <code>SWITCH #</code>, <code>REDUCE #</code>, <code>CORRESPONDING #</code>, <code>CONV #</code>, and string templates with <code>DATE = USER</code>) cleanly inside modular programs</li>
  <li>Using <code>screen-active = '0'</code> instead of <code>screen-input = '0'</code> to collapse inactive selection blocks, and <code>sy-cprog</code> for include/Dynpro variant safety</li>
  <li>Handling S/4HANA FI posting edge cases dynamically: filtering <code>SKB1</code> with <code>MITKZ</code>, <code>XINTB</code>, and <code>MWSKZ</code> blank, handling Coding Block popup <code>SAPLKACB 0002</code> in <code>FB01</code> BDC, formatting amounts with <code>WRITE ... CURRENCY ... NO-GROUPING</code>, and avoiding <code>CURR(13,2)</code> rounding surprises on 3-decimal tax rates</li>
  <li>Separating interactive <code>LP01</code> Print Preview from silent background OTF-to-PDF generation using <code>user_settings = space</code> before attaching PDFs to <code>CL_BCS</code></li>
</ul>
