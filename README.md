# StudyNest
Needs Node 22.5+ (no npm install). Run: `node server.js`, open http://localhost:3000
Demo logins: owner/owner123, teacher/teacher123, parent/parent123, student/student123 (change before real use)
Env: PORT, DB (sqlite file), TZ_NAME (default Asia/Karachi, decides what "today" means)
Single-page app: public/index.html + public/js/app.js (routes, views) + public/css/app.css. API, database and Excel export: server.js.
Owner portal: Reports (Excel export), edit students/teachers incl. passwords, WhatsApp/email reminders (icons).
Uploaded test papers (PDF/PNG/JPG/WebP, max 4 MB each, 10 per student per test) are stored in the uploads/ folder next to server.js. Back it up together with studynest.db.

## Online fee payment (Easypaisa / JazzCash)
PAYMENT_MODE=demo (default): payments are SIMULATED. The parent/student picks vouchers, a wallet and a number, then chooses
Approve / Insufficient balance / Decline on a demo panel. No real money moves and no MPIN is ever entered in this app.
Any other PAYMENT_MODE value refuses payments ("Online payments are not enabled yet") until a real gateway is added.
To go live: get merchant accounts from Easypaisa and JazzCash, then add an adapter in server.js (`gateway`) that
(1) asks the provider to push an approval request and (2) calls settle(paymentId, true|false) from the provider's
signed callback on a public HTTPS URL. Vouchers are only marked paid inside settle(). Test in the providers' sandboxes first.

## Attendance calendar and off days
Students and parents see a month calendar under "Attendance"; teachers under "My attendance"; the owner under "Attendance calendar" (filter by students/teachers, class and person) and marks teacher attendance on the Attendance page (Teachers tab).
Colours: present = light green, absent = red, leave = blue, off day = black. Off days are the weekly off days (default Sunday) and holidays, both set by the owner on the calendar page. Attendance cannot be marked on off days or future dates.

## Online fee payment (Easypaisa / JazzCash)
PAYMENT_MODE=demo (default): payments are SIMULATED. Parents/students choose a wallet, enter the mobile number, then pick
"Approve / Insufficient balance / Decline" on a demo panel. No money moves; use it to show and test the flow.
PAYMENT_MODE=live: refuses payments ("not enabled yet") until a real gateway adapter is added to `gateway` in server.js.
To go live you need a merchant account with each provider (they issue sandbox + live credentials and API docs) and a public
HTTPS address for their payment-result callback. A live adapter must (1) ask the provider to push an approval request in
initiate() and (2) call settle(paymentId, true|false, reason) only from the provider's signed callback. Vouchers are marked
paid only inside settle(), never from the browser.

## Welcome email to parents (new students)
When the owner admits a student and enters a parent email, the app emails the parent the portal link and the temporary
parent and student logins. Sender: m.ahsanfayyaz0302@gmail.com (temporary testing address). Setup, once:
1. Copy `.env.example` to `.env` (same folder as server.js).
2. In the Gmail account turn on 2-Step Verification, create an App password (Google Account > Security > App passwords)
   and paste the 16 letters after `SMTP_PASS=`. Never commit or share the `.env` file.
3. Restart `node server.js`. The "Student added" dialog tells the owner whether the email was sent or why it was not.
Emails contain temporary passwords, so parents are asked to change them (user menu at the top right > Change password).

## Updating an existing install
Copy the new `server.js` and the `public` folder over the old ones. KEEP your `studynest.db`, `.secret` and `uploads` folder:
the database upgrades itself on start (new tables/columns are added, nothing is removed).

## Profile, class teachers and the notice board
- Every user opens Profile, Change password and Logout from the round profile picture at the top right. Students and teachers can print their ID card from Profile.
- Each teacher has ONE assigned class (class teacher) and can mark daily attendance only for it. Other classes are optional lecture classes (diary, tests, remarks, results). The owner sets both when adding or editing a teacher. Existing teachers were given their first class as the assigned class; change it from Teachers > Edit if needed.
- Students and parents pay inside the Fees page (select vouchers, Generate voucher or Pay online).
- The owner creates, edits and deletes both notices and events from the Events & notices page; both appear on the notice board.

## Lectures box, student dashboard and AI insight
- Teacher dashboard: "Today's lectures" counts, for each class the teacher teaches (that has students) and each of their subjects, whether a diary entry
  exists for that class and subject today. Entry saved = lecture taken; otherwise pending. Holidays and weekly off days show no lectures.
  Set the teacher's subjects and classes in Teachers > Edit.
- Student/parent dashboard shows today's attendance, today's remarks per subject, a 14-day progress chart, the AI performance insight, upcoming tests and notices.
- Taken tests show a Result button on the Tests page (marks, percent and the uploaded test paper).
- AI insight: the collective remark and score are always calculated from the teachers' daily remarks. The wording is generated automatically; if
  ANTHROPIC_API_KEY is set in .env, Claude writes the summary and suggestions instead (falls back to the automatic text if the service is unreachable).

## Super admin and several schools (branches)
- A `superadmin` account manages every school. First start of a NEW database creates it as `superadmin` / `super123` (demo, change it).
  On an EXISTING database it is created once with a random password that is printed in the console (write it down), or the password in
  SUPERADMIN_PASSWORD if you set it in `.env`. Set or reset it any time with:  `node server.js reset-superadmin <password of 8+ characters>`
- Super admin portal: Dashboard (schools, students, teachers, this month's collected revenue, 6-month chart) and Schools (add a school with its
  principal, edit school and principal details, reset the principal's password, activate or deactivate, and open a school to see 12 months of revenue,
  strength and students per class). Revenue = fee vouchers marked paid, by billing month; cancelled fees are ignored.
- Deactivating a school's principal blocks EVERYONE in that school (principal, teachers, students, parents): they cannot sign in and anyone already signed in
  is signed out on their next click. Nothing is deleted. Activating the principal again restores access to all of them.
- Schools are fully separate: each has its own students, teachers, fees, notices, events and holidays, and shows its own name in the app, emails and messages.
- The super admin sees school totals only, not individual students' records.

## Performance summary and grade history
- Daily teacher performance (the daily remarks: Fair 40, Average 60, Good 80, Excellent 100) and test results are combined into a percentage and a grade
  per subject and overall, for each week and each month. Test % = total obtained marks / total marks of all tests in the period (never an average of test percentages).
  Combined % = daily % x daily weight + test % x test weight (default 50/50). If only one part exists in the period, that part is used on its own.
- Students and parents see it on the Dashboard, the student Profile and the Performance page (history, charts, subject-wise history, daily history, test-wise marks).
  Teachers (their own classes) and the principal open it with the chart icon on the Students page.
- The principal sets the weights and the grade bands on the Grading page. Saving recalculates every student. Default grades are the app's existing levels:
  Excellent 90+, Good 70+, Average 50+, Fair below 50.
- Records are updated automatically whenever a remark or a test mark is added, changed or removed. Each change to a stored record is logged in the
  `perf_revisions` table, and earlier weeks and months keep their own records. On first start the app builds records from the existing remarks and test results.

## Lecture timetable
- Principal: Timetable page. Choose a teacher, a class (one of that teacher's classes), the subject (one of that teacher's subjects) and the duration, tick the days
  and give each day its own start time (or use "Same time for all ticked days"). A teacher or a class cannot be booked for two lectures at the same time; the page
  explains any clash. Lectures can be edited or deleted (after a Yes/No confirmation) from the weekly timetable, and the teacher is notified of every change.
- Teacher: My schedule page with a Daily view (day tabs, each lecture with time, class, subject, duration and status) and a Weekly view (all days, today highlighted,
  off days marked). Status: Taken (a diary entry exists for that class and subject), Ongoing, Upcoming, Pending (time passed, not taken), Missed (an earlier day).
- The "Today's lectures" box on the teacher dashboard uses the timetable once a teacher has one (with times). A teacher with no timetable keeps the earlier behaviour:
  every class and subject they teach counts as one lecture a day.
- Times follow TZ_NAME (default Asia/Karachi).

## Leave requests: who sees and who decides
- A leave request is visible only to the student and their parents, the student's assigned class teacher (the teacher whose assigned class is the student's class) and the principal.
  Teachers who only teach the class as an extra lecture class, and teachers without an assigned class, do not see it. Other families never see it.
- Only the principal and the assigned class teacher can approve or reject, and a decision is final. They are also notified when the other one decides.
- When a request is sent, the principal and the class teacher get a notification; the student and parent are notified of the decision.

## Teacher salary
- The principal enters a teacher's monthly salary (whole rupees) in Teachers > Add or Edit, and sees it in the Teachers list and in the teacher's View dialog and the Teachers Excel report.
- The teacher sees it on their own Profile under "Salary details" (monthly, yearly, and the date it last changed) and gets a notification when it is changed.
- Nobody else can see it: other teachers, students, parents and the super admin have no access, and it is not on the printable teacher card.

## Animated weather box (teacher dashboard)
- The first section of the teacher dashboard has a live weather box. Its colours and animation follow the current weather: sunny (rotating sun), clear night (twinkling stars and moon),
  partly cloudy, cloudy, foggy, light rain, rainy (falling rain), thunderstorm (rain and lightning flashes) and snowy. The animation stays inside the box.
- Weather comes from Open-Meteo (free, no key). Set WEATHER_CITY, WEATHER_LAT and WEATHER_LON in `.env` for your school's city (default Lahore). It refreshes every 10 minutes.
- If the weather cannot be loaded the box says "Weather unavailable". For people who prefer reduced motion the animation is switched off and only the colours remain.

## Gender and CNIC
- Teacher form: Gender (required when adding) and the teacher's own CNIC. Student form: the student's Gender (required when adding) and the PARENT's CNIC. CNIC is 13 digits, entered
  with or without dashes and always stored as 35202-1234567-1. CNIC is optional; if given it must be valid. Two teachers in the same school cannot have the same CNIC.
- Who sees them: gender shows in the Students and Teachers lists, profiles and ID cards. CNIC numbers are visible only to the principal (lists' View and Edit dialogs, Excel reports)
  and to the person they belong to (a teacher's own profile, a parent's own profile). Class teachers, other teachers, students and the super admin cannot see anyone's CNIC.
  CNIC is not printed on ID cards. Editing a record without touching these fields never erases them.

## Teacher leave requests
- A teacher requests leave on the Leave requests page: type (Sick, Casual, Other), from and to dates (up to 60 days; today, the future or the last 7 days) and a reason. A pending request can be cancelled.
- The request goes to the principal only, who approves or rejects it (a decision is final) and both sides get a notification. Other teachers, students and parents never see it.
- Approved leave is marked as Leave in the teacher's attendance (an absent day is excused, a day already marked present is kept, off days are skipped), and the teacher's lectures on those days
  are cleared: the Today's lectures box and the My schedule page show "On leave" instead of Pending or Missed.
- The same page still holds the student leave requests of the teacher's assigned class, with the rules described above.

## Phone and tablet layout
- On screens up to 900px wide the app switches to a phone layout: a bottom tab bar (Home, Attendance/Schedule, Diary, Fees and a More button that opens the full menu), a slide-out menu with the user's name and school, and a compact top bar.
  Tables turn into one card per row (each value keeps its column name), dialogs slide up from the bottom, forms are single-column with large touch targets and 16px text (no zoom on focus),
  and the Save button on long lists (attendance, marks, remarks) stays in reach above the tab bar. The desktop layout is unchanged.
- The app can be added to the phone's home screen (it has an icon, a name and a standalone full-screen mode) from the browser menu: "Add to Home screen".
