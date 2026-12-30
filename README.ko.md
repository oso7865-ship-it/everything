<p align="center"><img src="assets/everything.png" width="300" alt="Everything"></p>

<h3 align="center">세상의 소프트웨어를 처음부터 다시 만들어 오픈소스로 공개합니다.</h3>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.es.md">Español</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong></p>

<!-- 앱 이름, 설명, 탐색 메뉴는 텍스트로 표시합니다. Everything 로고와 앱 아이콘, 상단 배너는 이미지입니다. -->

<p align="center"><img src="assets/hero/variants/34-app-wall-intact.png" width="100%" alt="Everything의 다양한 앱 화면을 한데 모은 배너"></p>

Everything은 Office, Slack, Photoshop, AutoCAD 등 독점 소프트웨어를 대체할 수 있는 무료 오픈소스 앱을 만드는 프로젝트입니다. 이 저장소에는 프로젝트에서 개발한 앱과 도구를 모두 모았습니다.

[오피스](#오피스) · [협업](#협업) · [창작 도구](#창작-도구) · [공학 설계](#공학-설계) · [생산성](#생산성) · [재무](#재무) · [기업 업무](#기업-업무) · [개발 도구](#개발-도구) · [게임](#게임)

<br>

## 시작하기

Node.js 22.12 이상이 필요합니다. 아래 명령어에서 `[app-name]`을 실행할 앱의 폴더 이름으로 바꿔 주세요. 예를 들어 Wiki를 실행하려면 `cd everything/src/wiki`를 입력하세요.

```sh
git clone https://github.com/HeyPuter/everything.git
cd everything/src/[app-name]
npm install
npm run dev
```

<br>

## 오피스

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://spreadsheet.puter.com/"><img src="src/spreadsheet/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://spreadsheet.puter.com/">Spreadsheet</a></strong><br>스프레드시트</td><td width="420" valign="middle">Microsoft Excel, Google Sheets, Apple Numbers</td><td width="150" valign="middle" nowrap><a href="https://spreadsheet.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/spreadsheet/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://documents.puter.com/"><img src="src/documents/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://documents.puter.com/">Documents</a></strong><br>문서 작성</td><td width="420" valign="middle">Microsoft Word, Google Docs, Apple Pages</td><td width="150" valign="middle" nowrap><a href="https://documents.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/documents/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://presentation.puter.com/"><img src="src/presentation/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://presentation.puter.com/">Presentation</a></strong><br>프레젠테이션</td><td width="420" valign="middle">Microsoft PowerPoint, Google Slides, Apple Keynote</td><td width="150" valign="middle" nowrap><a href="https://presentation.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/presentation/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://whiteboard.puter.com/"><img src="src/whiteboard/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://whiteboard.puter.com/">Whiteboard</a></strong><br>온라인 화이트보드</td><td width="420" valign="middle">Miro, Microsoft Whiteboard, FigJam</td><td width="150" valign="middle" nowrap><a href="https://whiteboard.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/whiteboard/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://pdf.puter.com/"><img src="src/pdf/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://pdf.puter.com/">PDF</a></strong><br>PDF 편집</td><td width="420" valign="middle">Adobe Acrobat, PDF Expert</td><td width="150" valign="middle" nowrap><a href="https://pdf.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/pdf/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://notes.puter.com/"><img src="src/notes/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://notes.puter.com/">Notes</a></strong><br>노트</td><td width="420" valign="middle">Microsoft OneNote, Evernote, Apple Notes</td><td width="150" valign="middle" nowrap><a href="https://notes.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/notes/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://records.puter.com/"><img src="src/records/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://records.puter.com/">Records</a></strong><br>관계형 데이터 관리</td><td width="420" valign="middle">Airtable, Microsoft Access, Baserow</td><td width="150" valign="middle" nowrap><a href="https://records.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/records/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://builder.puter.com/"><img src="https://raw.githubusercontent.com/HeyPuter/builder/main/icon-256.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://builder.puter.com/">AI Site Builder</a></strong><br>AI 웹사이트 제작</td><td width="420" valign="middle">Lovable, Replit, v0</td><td width="150" valign="middle" nowrap><a href="https://builder.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="https://github.com/HeyPuter/builder">소스 코드</a></td></tr>
</table>

<br>

## 협업

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://meetings.puter.com/"><img src="src/meetings/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://meetings.puter.com/">Meetings</a></strong><br>화상 회의</td><td width="420" valign="middle">Zoom, Google Meet, Microsoft Teams</td><td width="150" valign="middle" nowrap><a href="https://meetings.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/meetings/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://teamchat.puter.com/"><img src="src/teamchat/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://teamchat.puter.com/">Teamchat</a></strong><br>팀 채팅</td><td width="420" valign="middle">Slack, Microsoft Teams, Google Chat</td><td width="150" valign="middle" nowrap><a href="https://teamchat.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/teamchat/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://email.puter.com/"><img src="src/email/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://email.puter.com/">Email</a></strong><br>이메일</td><td width="420" valign="middle">Gmail, Microsoft Outlook, Apple Mail</td><td width="150" valign="middle" nowrap><a href="https://email.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/email/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://contacts.puter.com/"><img src="src/contacts/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://contacts.puter.com/">Contacts</a></strong><br>연락처</td><td width="420" valign="middle">Google Contacts, Apple Contacts</td><td width="150" valign="middle" nowrap><a href="https://contacts.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/contacts/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://calendar.puter.com/"><img src="src/calendar/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://calendar.puter.com/">Calendar</a></strong><br>일정 관리</td><td width="420" valign="middle">Google Calendar, Apple Calendar, Outlook Calendar</td><td width="150" valign="middle" nowrap><a href="https://calendar.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/calendar/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://sign.puter.com/"><img src="src/signatures/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://sign.puter.com/">Signatures</a></strong><br>전자 서명</td><td width="420" valign="middle">DocuSign, Adobe Acrobat Sign, Dropbox Sign</td><td width="150" valign="middle" nowrap><a href="https://sign.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/signatures/">소스 코드</a></td></tr>
</table>

<br>

## 창작 도구

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://ps.puter.com/"><img src="src/photo-studio/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://ps.puter.com/">Photo Studio</a></strong><br>사진 편집</td><td width="420" valign="middle">Adobe Photoshop, Pixelmator</td><td width="150" valign="middle" nowrap><a href="https://ps.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/photo-studio/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://vs.puter.com/"><img src="src/video-studio/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://vs.puter.com/">Video Studio</a></strong><br>영상 편집</td><td width="420" valign="middle">CapCut, Adobe Premiere Pro, Final Cut Pro, DaVinci Resolve</td><td width="150" valign="middle" nowrap><a href="https://vs.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/video-studio/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://ves.puter.com/"><img src="src/vector-studio/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://ves.puter.com/">Vector Studio</a></strong><br>벡터 그래픽 편집</td><td width="420" valign="middle">Adobe Illustrator, CorelDRAW, Affinity Designer</td><td width="150" valign="middle" nowrap><a href="https://ves.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/vector-studio/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://as.puter.com/"><img src="src/audio-studio/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://as.puter.com/">Audio Studio</a></strong><br>오디오 편집</td><td width="420" valign="middle">Adobe Audition, Sound Forge</td><td width="150" valign="middle" nowrap><a href="https://as.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/audio-studio/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://ms.puter.com/"><img src="src/music-studio/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://ms.puter.com/">Music Studio</a></strong><br>음악 제작</td><td width="420" valign="middle">FL Studio, Ableton Live, Logic Pro</td><td width="150" valign="middle" nowrap><a href="https://ms.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/music-studio/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://3d.puter.com/"><img src="src/3d/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://3d.puter.com/">3D Studio</a></strong><br>3D 모델링</td><td width="420" valign="middle">Autodesk Maya, SketchUp</td><td width="150" valign="middle" nowrap><a href="https://3d.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/3d/">소스 코드</a></td></tr>
</table>

<br>

## 공학 설계

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://cad.puter.com/"><img src="src/cad/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://cad.puter.com/">CAD</a></strong><br>컴퓨터 지원 설계</td><td width="420" valign="middle">AutoCAD, DraftSight, BricsCAD</td><td width="150" valign="middle" nowrap><a href="https://cad.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/cad/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://parametric.puter.com/"><img src="src/parametric/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://parametric.puter.com/">Parametric</a></strong><br>파라메트릭 모델링</td><td width="420" valign="middle">SolidWorks, Autodesk Fusion, Autodesk Inventor</td><td width="150" valign="middle" nowrap><a href="https://parametric.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/parametric/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://circuits.puter.com/"><img src="src/circuits/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://circuits.puter.com/">Circuits</a></strong><br>전자 회로 설계</td><td width="420" valign="middle">Altium Designer, Autodesk Eagle, OrCAD</td><td width="150" valign="middle" nowrap><a href="https://circuits.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/circuits/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://bd.puter.com/"><img src="src/building-design/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://bd.puter.com/">Building Design</a></strong><br>건축 설계</td><td width="420" valign="middle">Autodesk Revit, ArchiCAD, Vectorworks</td><td width="150" valign="middle" nowrap><a href="https://bd.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/building-design/">소스 코드</a></td></tr>
</table>

<br>

## 생산성

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://tasks.puter.com/"><img src="./src/tasks/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://tasks.puter.com/">Tasks</a></strong><br>할 일 관리</td><td width="420" valign="middle">Todoist, Microsoft To Do, TickTick</td><td width="150" valign="middle" nowrap><a href="https://tasks.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/tasks/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://projects.puter.com/"><img src="src/projects/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://projects.puter.com/">Projects</a></strong><br>프로젝트 관리</td><td width="420" valign="middle">Trello, Asana, monday.com</td><td width="150" valign="middle" nowrap><a href="https://projects.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/projects/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://wiki.puter.com/"><img src="src/wiki/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://wiki.puter.com/">Wiki</a></strong><br>위키</td><td width="420" valign="middle">Notion, Confluence, Coda</td><td width="150" valign="middle" nowrap><a href="https://wiki.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/wiki/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://tt.puter.com/"><img src="./src/time-tracking/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://tt.puter.com/">Time Tracking</a></strong><br>작업 시간 기록</td><td width="420" valign="middle">Toggl Track, Harvest, Clockify</td><td width="150" valign="middle" nowrap><a href="https://tt.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/time-tracking/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://survey.puter.com/"><img src="src/survey/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://survey.puter.com/">Surveys</a></strong><br>설문 조사</td><td width="420" valign="middle">SurveyMonkey, Google Forms, Typeform</td><td width="150" valign="middle" nowrap><a href="https://survey.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/survey/">소스 코드</a></td></tr>
</table>

<br>

## 재무

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://accounting.puter.com/"><img src="src/accounting/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://accounting.puter.com/">Accounting</a></strong><br>회계</td><td width="420" valign="middle">QuickBooks Online, Xero, Wave Accounting</td><td width="150" valign="middle" nowrap><a href="https://accounting.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/accounting/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://invoicing.puter.com/"><img src="src/invoicing/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://invoicing.puter.com/">Invoicing</a></strong><br>청구서 발행</td><td width="420" valign="middle">FreshBooks, Zoho Invoice, Wave Invoicing</td><td width="150" valign="middle" nowrap><a href="https://invoicing.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/invoicing/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://expenses.puter.com/"><img src="src/expense/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://expenses.puter.com/">Expenses</a></strong><br>경비 관리</td><td width="420" valign="middle">Expensify, SAP Concur, Zoho Expense</td><td width="150" valign="middle" nowrap><a href="#link-status">체험하기</a>&nbsp;|&nbsp;<a href="src/expense/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://captable.puter.com/"><img src="src/cap-table/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://captable.puter.com/">Cap Table</a></strong><br>지분 관리</td><td width="420" valign="middle">Carta, Pulley</td><td width="150" valign="middle" nowrap><a href="https://captable.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/cap-table/">소스 코드</a></td></tr>
</table>

<br>

## 기업 업무

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://crm.puter.com/"><img src="src/crm/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://crm.puter.com/">CRM</a></strong><br>고객 관계 관리</td><td width="420" valign="middle">Salesforce, HubSpot CRM, Pipedrive</td><td width="150" valign="middle" nowrap><a href="https://crm.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/crm/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://help.puter.com/"><img src="src/help-desk/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://help.puter.com/">Help Desk</a></strong><br>고객 지원</td><td width="420" valign="middle">Zendesk, Freshdesk, Intercom, Help Scout</td><td width="150" valign="middle" nowrap><a href="https://help.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/help-desk/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://contracts.puter.com/"><img src="src/contracts/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://contracts.puter.com/">Contracts</a></strong><br>계약 관리</td><td width="420" valign="middle">ContractSafe, Juro</td><td width="150" valign="middle" nowrap><a href="https://contracts.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/contracts/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://pos.puter.com/"><img src="src/pos/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://pos.puter.com/">Point of Sale</a></strong><br>판매 시점 관리</td><td width="420" valign="middle">Square POS, Shopify POS, Lightspeed</td><td width="150" valign="middle" nowrap><a href="https://pos.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/pos/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://inventory.puter.com/"><img src="src/inventory/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://inventory.puter.com/">Inventory</a></strong><br>재고 관리</td><td width="420" valign="middle">Zoho Inventory, Sortly, inFlow Inventory</td><td width="150" valign="middle" nowrap><a href="https://inventory.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/inventory/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><img src="src/assets/icon-128.png" width="48" height="48" alt="" align="center"> &nbsp; <strong><a href="../equipment/">Assets</a></strong><br>자산 관리</td><td width="420" valign="middle">Asset Panda, EZOfficeInventory</td><td width="150" valign="middle" nowrap><a href="#link-status">체험하기</a>&nbsp;|&nbsp;<a href="src/assets/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://hiring.puter.com/"><img src="src/hiring/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://hiring.puter.com/">Hiring</a></strong><br>채용 관리</td><td width="420" valign="middle">Greenhouse, Lever, Workable</td><td width="150" valign="middle" nowrap><a href="https://hiring.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/hiring/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://shifts.puter.com/"><img src="src/shifts/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://shifts.puter.com/">Shifts</a></strong><br>교대 근무 관리</td><td width="420" valign="middle">Deputy, When I Work, Homebase</td><td width="150" valign="middle" nowrap><a href="https://shifts.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/shifts/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://childcare.puter.com/"><img src="src/childcare/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://childcare.puter.com/">Childcare</a></strong><br>보육 관리</td><td width="420" valign="middle">brightwheel, Procare, HiMama</td><td width="150" valign="middle" nowrap><a href="https://childcare.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/childcare/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://fieldservice.puter.com/"><img src="src/field-service/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://fieldservice.puter.com/">Field Service</a></strong><br>현장 서비스 관리</td><td width="420" valign="middle">Jobber, Housecall Pro, ServiceTitan</td><td width="150" valign="middle" nowrap><a href="https://fieldservice.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/field-service/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://legal.puter.com/"><img src="src/legal/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://legal.puter.com/">Legal</a></strong><br>법률 사무 관리</td><td width="420" valign="middle">Clio, MyCase, PracticePanther</td><td width="150" valign="middle" nowrap><a href="https://legal.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/legal/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://fleet.puter.com/"><img src="src/fleet/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://fleet.puter.com/">Fleet</a></strong><br>차량 관리</td><td width="420" valign="middle">Fleetio, Samsara Fleet Maintenance, Whip Around</td><td width="150" valign="middle" nowrap><a href="https://fleet.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/fleet/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><img src="src/property-management/icon-128.png" width="48" height="48" alt="" align="center"> &nbsp; <strong><a href="src/property-management/">Property Management</a></strong><br>부동산 관리</td><td width="420" valign="middle">Buildium, AppFolio, Rent Manager</td><td width="150" valign="middle" nowrap><a href="#link-status">체험하기</a>&nbsp;|&nbsp;<a href="src/property-management/">소스 코드</a></td></tr>
</table>

<br>

## 개발 도구

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">대체할 수 있는 제품</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://apic.puter.com/"><img src="src/api-client/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://apic.puter.com/">API Client</a></strong><br>API 테스트</td><td width="420" valign="middle">Postman, Insomnia, Hoppscotch</td><td width="150" valign="middle" nowrap><a href="https://apic.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/api-client/">소스 코드</a></td></tr>
</table>

<br>

## 게임

<table width="100%">
<tr><th width="296" align="left">앱</th><th width="420" align="left">설명</th><th width="150" align="left">링크</th></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://chess.puter.com/"><img src="src/chess/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://chess.puter.com/">Chess</a></strong><br>체스</td><td width="420" valign="middle">대국 시계로 제한 시간을 설정하고 컴퓨터나 친구와 체스를 둘 수 있습니다. 온라인 대국도 지원합니다.</td><td width="150" valign="middle" nowrap><a href="https://chess.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/chess/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://backgammon.puter.com/"><img src="src/backgammon/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://backgammon.puter.com/">Backgammon</a></strong><br>백개먼</td><td width="420" valign="middle">한 기기에서 또는 온라인으로 컴퓨터나 친구와 대결할 수 있습니다.</td><td width="150" valign="middle" nowrap><a href="https://backgammon.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/backgammon/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://checkers.puter.com/"><img src="src/checkers/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://checkers.puter.com/">Checkers</a></strong><br>체커</td><td width="420" valign="middle">미국식 체커 규칙으로 컴퓨터나 친구와 대결할 수 있습니다.</td><td width="150" valign="middle" nowrap><a href="https://checkers.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/checkers/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://solitaire.puter.com/"><img src="src/solitaire/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://solitaire.puter.com/">Solitaire</a></strong><br>솔리테어</td><td width="420" valign="middle">클론다이크와 스파이더를 즐기고 진행 상황을 클라우드에 저장할 수 있습니다. 클론다이크에서는 카드를 한 장씩 또는 세 장씩 뽑고 베이거스 채점 방식을 선택할 수 있습니다.</td><td width="150" valign="middle" nowrap><a href="https://solitaire.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/solitaire/">소스 코드</a></td></tr>
<tr><td width="296" valign="middle" nowrap><a href="https://sudoku.puter.com/"><img src="src/sudoku/icon-128.png" width="48" height="48" alt="" align="center"></a> &nbsp; <strong><a href="https://sudoku.puter.com/">Sudoku</a></strong><br>스도쿠</td><td width="420" valign="middle">네 가지 난이도와 매일 새로운 퍼즐을 제공합니다. 힌트에서 풀이 과정도 확인할 수 있습니다.</td><td width="150" valign="middle" nowrap><a href="https://sudoku.puter.com/">체험하기</a>&nbsp;|&nbsp;<a href="src/sudoku/">소스 코드</a></td></tr>
</table>

<br>

## 라이선스

별도 표시가 없는 한 이 저장소의 모든 콘텐츠, 하위 프로젝트, 모듈 및 구성 요소에는 [MIT 라이선스](LICENSE)가 적용됩니다. 저장소에 포함된 외부 라이브러리에는 각 라이브러리의 라이선스가 적용될 수 있습니다.
