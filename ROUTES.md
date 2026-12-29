# API routes

All 153 endpoints of the Creative S Academy API.

- **Local address:** `http://127.0.0.1:8000/api/v1` (add the path from the table)
- **Token = Yes:** send `Authorization: Bearer {token}`. Students, affiliates and instructors each use the token from their own login.
- **Always send** `Accept: application/json`
- **Request fields and example replies:** import [creative-s-academy-api.openapi.json](creative-s-academy-api.openapi.json) into Postman, Hoppscotch, Bruno or another API app.

## Contents

| User | Routes | Groups |
|---|---|---|
| [Public](#public) | 12 | [Website](#public-website), [Affiliate link](#public-affiliate-link) |
| [Student](#student) | 58 | [Login and sign-up](#student-login-and-sign-up), [Reset password](#student-reset-password), [Account](#student-account), [Notifications](#student-notifications), [Support](#student-support), [Checkout and payments](#student-checkout-and-payments), [Courses](#student-courses), [Course pages](#student-course-pages), [Videos, resources and classes](#student-videos-resources-and-classes), [Exams and assignments](#student-exams-and-assignments), [File upload](#student-file-upload), [Browser notifications](#student-browser-notifications) |
| [Affiliate](#affiliate) | 33 | [Login and sign-up](#affiliate-login-and-sign-up), [Reset password](#affiliate-reset-password), [Account](#affiliate-account), [Notifications](#affiliate-notifications), [Support](#affiliate-support), [Profile details](#affiliate-profile-details), [Payouts](#affiliate-payouts), [Referrals and earnings](#affiliate-referrals-and-earnings) |
| [Instructor](#instructor) | 50 | [Login and sign-up](#instructor-login-and-sign-up), [Reset password](#instructor-reset-password), [Account](#instructor-account), [Notifications](#instructor-notifications), [Support](#instructor-support), [Dashboard and batches](#instructor-dashboard-and-batches), [Classes and attendance](#instructor-classes-and-attendance), [Grading](#instructor-grading), [Earnings](#instructor-earnings), [Profile details](#instructor-profile-details), [Payouts](#instructor-payouts) |

## Public

### Public: Website

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/home` | Home page content | No | 120 a minute | `HomeController@index` |
| `GET` | `/popups` | Active popups | No | 120 a minute | `PopupController@index` |
| `GET` | `/categories` | Categories with their courses | No | 120 a minute | `CategoryController@index` |
| `GET` | `/courses` | List or search courses | No | 120 a minute | `CourseController@index` |
| `GET` | `/courses/{course}` | One course | No | 120 a minute | `CourseController@show` |
| `GET` | `/combos` | Combos on sale | No | 120 a minute | `ComboController@index` |
| `GET` | `/combos/{combo}` | One combo | No | 120 a minute | `ComboController@show` |
| `GET` | `/payment-accounts` | Where students can send money | No | 120 a minute | `PaymentController@accounts` |
| `GET` | `/certificates/{token}` | A certificate | No | 120 a minute | `CertificateController@show` |
| `GET` | `/certificates/{token}/download` | Download a certificate | No | 120 a minute | `CertificateController@download` |

### Public: Affiliate link

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/ref/{ref_code}/click` | Record a click on an affiliate link | No | 120 a minute | `AffiliateClickController@click` |
| `GET` | `/ref/attribution` | Who referred this visitor | No | 120 a minute | `AffiliateClickController@attribution` |

## Student

### Student: Login and sign-up

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/student/register` | Sign up, step 1 | No | 5 a minute | `AuthController@register` |
| `POST` | `/student/login` | Log in, step 1 | No | 5 a minute for one login and IP | `AuthController@login` |
| `POST` | `/student/login/send-code` | Send the code, step 2 | No | 10 a minute for one challenge and IP | `AuthController@sendCode` |
| `POST` | `/student/login/verify` | Verify the code, step 3 | No | 10 a minute for one challenge and IP | `AuthController@verify` |
| `POST` | `/student/logout` | Log out | Yes | - | `AuthController@logout` |

### Student: Reset password

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/student/password/reset/start` | Reset password, step 1 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@start` |
| `POST` | `/student/password/reset/send-code` | Send the code, step 2 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@sendCode` |
| `POST` | `/student/password/reset/verify-code` | Verify the code, step 3 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@verifyCode` |
| `POST` | `/student/password/reset/complete` | Set the new password, step 4 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@complete` |

### Student: Account

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/me` | The signed-in student | Yes | - | `AuthController@me` |
| `POST` | `/student/profile` | Save the profile | Yes | 20 a minute | `AccountController@profile` |
| `PUT` | `/student/password` | Change the password | Yes | 10 a minute | `AccountController@password` |
| `GET` | `/student/devices` | Signed-in devices | Yes | - | `DeviceController@index` |

### Student: Notifications

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/notifications` | Notifications | Yes | 60 a minute | `NotificationController@index` |
| `POST` | `/student/notifications/{id}/read` | Mark one as read | Yes | 120 a minute | `NotificationController@read` |
| `POST` | `/student/notifications/read-all` | Mark all as read | Yes | 30 a minute | `NotificationController@readAll` |

### Student: Support

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/support/tickets` | My tickets | Yes | 60 a minute | `SupportTicketController@index` |
| `POST` | `/student/support/tickets` | Open a ticket | Yes | 60 a minute | `SupportTicketController@store` |
| `GET` | `/student/support/tickets/{ticketNo}` | One ticket and its messages | Yes | 60 a minute | `SupportTicketController@show` |
| `POST` | `/student/support/tickets/{ticketNo}/replies` | Reply to a ticket | Yes | 60 a minute | `SupportTicketController@reply` |
| `POST` | `/student/support/tickets/{ticketNo}/close` | Close a ticket | Yes | 60 a minute | `SupportTicketController@close` |
| `GET` | `/student/support/attachments/{attachment}` | Open an attachment | Yes | 60 a minute | `SupportTicketController@attachment` |

### Student: Checkout and payments

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/student/checkout/quote` | Price preview | Yes | 30 a minute | `CheckoutController@quote` |
| `POST` | `/student/checkout/order` | Create the order | Yes | 10 a minute | `CheckoutController@store` |
| `GET` | `/student/orders` | My orders | Yes | - | `OrderController@index` |
| `GET` | `/student/orders/{orderNo}` | One order | Yes | - | `OrderController@show` |
| `POST` | `/student/payments` | Submit a payment | Yes | 10 a minute | `PaymentController@store` |
| `GET` | `/student/payments` | My payments | Yes | - | `PaymentController@index` |

### Student: Courses

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/dashboard` | Dashboard | Yes | - | `DashboardController@index` |
| `GET` | `/student/enrollments` | My courses | Yes | - | `EnrollmentController@index` |
| `POST` | `/student/enrollments/{enrollmentId}/renew` | Renew access | Yes | 10 a minute | `EnrollmentController@renew` |
| `GET` | `/student/certificates` | My certificates | Yes | - | `StudentCertificateController@index` |

### Student: Course pages

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/learn/{courseSlug}` | Course home | Yes | - | `LearnController@overview` |
| `GET` | `/student/learn/{courseSlug}/outline` | Stages, modules and items | Yes | - | `LearnController@outline` |
| `GET` | `/student/learn/{courseSlug}/modules/{moduleId}` | One module with its items | Yes | - | `LearnController@module` |
| `GET` | `/student/learn/{courseSlug}/schedule` | Schedule | Yes | - | `LearnController@schedule` |
| `GET` | `/student/learn/{courseSlug}/results` | My results | Yes | - | `LearnController@results` |
| `GET` | `/student/learn/{courseSlug}/attendance` | My attendance | Yes | - | `LearnController@attendance` |
| `GET` | `/student/learn/{courseSlug}/resources` | Resources | Yes | - | `LearnController@resources` |

### Student: Videos, resources and classes

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/items/{itemId}/play` | Play a recorded video | Yes | 60 a minute | `LearningController@play` |
| `POST` | `/student/items/{itemId}/position` | Save the video position | Yes | 2 a minute | `LearningController@position` |
| `POST` | `/student/items/{itemId}/complete` | Mark a video as complete | Yes | 30 a minute | `LearningController@complete` |
| `GET` | `/student/items/{itemId}/resource` | Open a resource | Yes | 60 a minute | `LearningController@resource` |
| `POST` | `/student/classes/{classId}/join` | Join a live class | Yes | 20 a minute | `ClassController@join` |
| `GET` | `/student/classes/{classId}/recording` | Play a class recording | Yes | - | `ClassController@recording` |
| `POST` | `/student/classes/{classId}/recording/position` | Save the recording position | Yes | 2 a minute | `ClassController@recordingPosition` |
| `POST` | `/student/classes/{classId}/recording/complete` | Mark a recording as complete | Yes | 30 a minute | `ClassController@completeRecording` |

### Student: Exams and assignments

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/exams/{examId}` | One exam | Yes | - | `SubmissionController@exam` |
| `POST` | `/student/exams/{examId}/answer` | Send an exam answer | Yes | 10 a minute | `SubmissionController@submitExam` |
| `GET` | `/student/assignments/{assignmentId}` | One assignment | Yes | - | `SubmissionController@assignment` |
| `POST` | `/student/assignments/{assignmentId}/submission` | Submit an assignment | Yes | 10 a minute | `SubmissionController@submitAssignment` |

### Student: File upload

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/student/uploads` | Start an upload, step 1 | Yes | 20 a minute | `StudentUploadController@initiate` |
| `POST` | `/student/uploads/{uploadId}/chunk` | Send one piece, step 2 | Yes | 300 a minute | `StudentUploadController@chunk` |
| `POST` | `/student/uploads/{uploadId}/complete` | Finish the upload, step 3 | Yes | 20 a minute | `StudentUploadController@complete` |
| `GET` | `/student/uploads/{uploadId}/status` | Upload status | Yes | 120 a minute | `StudentUploadController@status` |

### Student: Browser notifications

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/student/push` | The key to subscribe with | Yes | - | `PushSubscriptionController@show` |
| `POST` | `/student/push/subscribe` | Turn on for this browser | Yes | 10 a minute | `PushSubscriptionController@subscribe` |
| `POST` | `/student/push/unsubscribe` | Turn off for this browser | Yes | 10 a minute | `PushSubscriptionController@unsubscribe` |

## Affiliate

### Affiliate: Login and sign-up

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/affiliate/register` | Sign up, step 1 | No | 5 a minute | `AuthController@register` |
| `POST` | `/affiliate/login` | Log in, step 1 | No | 5 a minute for one login and IP | `AuthController@login` |
| `POST` | `/affiliate/login/send-code` | Send the code, step 2 | No | 10 a minute for one challenge and IP | `AuthController@sendCode` |
| `POST` | `/affiliate/login/verify` | Verify the code, step 3 | No | 10 a minute for one challenge and IP | `AuthController@verify` |
| `POST` | `/affiliate/logout` | Log out | Yes | - | `AuthController@logout` |

### Affiliate: Reset password

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/affiliate/password/reset/start` | Reset password, step 1 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@start` |
| `POST` | `/affiliate/password/reset/send-code` | Send the code, step 2 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@sendCode` |
| `POST` | `/affiliate/password/reset/verify-code` | Verify the code, step 3 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@verifyCode` |
| `POST` | `/affiliate/password/reset/complete` | Set the new password, step 4 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@complete` |

### Affiliate: Account

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/affiliate/me` | The signed-in affiliate | Yes | - | `AuthController@me` |
| `POST` | `/affiliate/profile` | Save the profile | Yes | 20 a minute | `AccountController@profile` |
| `PUT` | `/affiliate/password` | Change the password | Yes | 10 a minute | `AccountController@password` |
| `GET` | `/affiliate/devices` | Signed-in devices | Yes | - | `DeviceController@index` |

### Affiliate: Notifications

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/affiliate/notifications` | Notifications | Yes | 60 a minute | `NotificationController@index` |
| `POST` | `/affiliate/notifications/{id}/read` | Mark one as read | Yes | 120 a minute | `NotificationController@read` |
| `POST` | `/affiliate/notifications/read-all` | Mark all as read | Yes | 30 a minute | `NotificationController@readAll` |

### Affiliate: Support

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/affiliate/support/tickets` | My tickets | Yes | 60 a minute | `SupportTicketController@index` |
| `POST` | `/affiliate/support/tickets` | Open a ticket | Yes | 60 a minute | `SupportTicketController@store` |
| `GET` | `/affiliate/support/tickets/{ticketNo}` | One ticket and its messages | Yes | 60 a minute | `SupportTicketController@show` |
| `POST` | `/affiliate/support/tickets/{ticketNo}/replies` | Reply to a ticket | Yes | 60 a minute | `SupportTicketController@reply` |
| `POST` | `/affiliate/support/tickets/{ticketNo}/close` | Close a ticket | Yes | 60 a minute | `SupportTicketController@close` |
| `GET` | `/affiliate/support/attachments/{attachment}` | Open an attachment | Yes | 60 a minute | `SupportTicketController@attachment` |

### Affiliate: Profile details

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/affiliate/details` | My details | Yes | 60 a minute | `ProfileDetailsController@show` |
| `POST` | `/affiliate/details` | Save my details | Yes | 20 a minute | `ProfileDetailsController@update` |
| `GET` | `/affiliate/details/document` | My ID document | Yes | 30 a minute | `ProfileDetailsController@document` |

### Affiliate: Payouts

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/affiliate/payouts` | Balance and payout requests | Yes | 60 a minute | `PayoutController@index` |
| `POST` | `/affiliate/payouts` | Ask for a payout | Yes | 10 a minute | `PayoutController@store` |
| `POST` | `/affiliate/payouts/{payout}/cancel` | Cancel the open request | Yes | 10 a minute | `PayoutController@cancel` |

### Affiliate: Referrals and earnings

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/affiliate/share` | Courses and combos to share | Yes | 60 a minute | `Affiliate\ShareController@show` |
| `GET` | `/affiliate/referrals` | Clicks and sign-ups | Yes | 60 a minute | `Affiliate\ReferralController@index` |
| `GET` | `/affiliate/earnings` | Commissions | Yes | 60 a minute | `Affiliate\EarningController@index` |
| `GET` | `/affiliate/earnings/{commission}` | One commission | Yes | 60 a minute | `Affiliate\EarningController@show` |
| `GET` | `/affiliate/commission-rate` | Commission rules | Yes | - | `Affiliate\CommissionRateController@show` |

## Instructor

### Instructor: Login and sign-up

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/instructor/register` | Sign up, step 1 | No | 5 a minute | `AuthController@register` |
| `POST` | `/instructor/login` | Log in, step 1 | No | 5 a minute for one login and IP | `AuthController@login` |
| `POST` | `/instructor/login/send-code` | Send the code, step 2 | No | 10 a minute for one challenge and IP | `AuthController@sendCode` |
| `POST` | `/instructor/login/verify` | Verify the code, step 3 | No | 10 a minute for one challenge and IP | `AuthController@verify` |
| `POST` | `/instructor/logout` | Log out | Yes | - | `AuthController@logout` |

### Instructor: Reset password

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `POST` | `/instructor/password/reset/start` | Reset password, step 1 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@start` |
| `POST` | `/instructor/password/reset/send-code` | Send the code, step 2 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@sendCode` |
| `POST` | `/instructor/password/reset/verify-code` | Verify the code, step 3 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@verifyCode` |
| `POST` | `/instructor/password/reset/complete` | Set the new password, step 4 | No | 5 a minute for each step, 20 a minute for one IP | `PasswordResetController@complete` |

### Instructor: Account

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/me` | The signed-in instructor | Yes | - | `AuthController@me` |
| `POST` | `/instructor/profile` | Save the profile | Yes | 20 a minute | `AccountController@profile` |
| `PUT` | `/instructor/password` | Change the password | Yes | 10 a minute | `AccountController@password` |
| `GET` | `/instructor/devices` | Signed-in devices | Yes | - | `DeviceController@index` |

### Instructor: Notifications

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/notifications` | Notifications | Yes | 60 a minute | `NotificationController@index` |
| `POST` | `/instructor/notifications/{id}/read` | Mark one as read | Yes | 120 a minute | `NotificationController@read` |
| `POST` | `/instructor/notifications/read-all` | Mark all as read | Yes | 30 a minute | `NotificationController@readAll` |

### Instructor: Support

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/support/tickets` | My tickets | Yes | 60 a minute | `SupportTicketController@index` |
| `POST` | `/instructor/support/tickets` | Open a ticket | Yes | 60 a minute | `SupportTicketController@store` |
| `GET` | `/instructor/support/tickets/{ticketNo}` | One ticket and its messages | Yes | 60 a minute | `SupportTicketController@show` |
| `POST` | `/instructor/support/tickets/{ticketNo}/replies` | Reply to a ticket | Yes | 60 a minute | `SupportTicketController@reply` |
| `POST` | `/instructor/support/tickets/{ticketNo}/close` | Close a ticket | Yes | 60 a minute | `SupportTicketController@close` |
| `GET` | `/instructor/support/attachments/{attachment}` | Open an attachment | Yes | 60 a minute | `SupportTicketController@attachment` |

### Instructor: Dashboard and batches

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/home` | Dashboard | Yes | 120 a minute | `Instructor\HomeController@show` |
| `GET` | `/instructor/batches` | My batches | Yes | 120 a minute | `Instructor\BatchController@index` |
| `GET` | `/instructor/batches/{code}` | Batch overview | Yes | 120 a minute | `Instructor\BatchController@show` |
| `GET` | `/instructor/batches/{code}/classes` | Class schedule | Yes | 120 a minute | `Instructor\BatchController@classes` |
| `GET` | `/instructor/batches/{code}/exams` | Exams they grade | Yes | 120 a minute | `Instructor\BatchController@exams` |
| `GET` | `/instructor/batches/{code}/assignments` | Assignments they grade | Yes | 120 a minute | `Instructor\BatchController@assignments` |
| `GET` | `/instructor/batches/{code}/students` | Students | Yes | 120 a minute | `Instructor\BatchController@students` |
| `GET` | `/instructor/batches/{code}/fund` | Instructor fund | Yes | 120 a minute | `Instructor\BatchController@fund` |
| `GET` | `/instructor/batches/{code}/fund/payments` | Payments into the fund | Yes | 120 a minute | `Instructor\BatchController@fundPayments` |

### Instructor: Classes and attendance

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/classes/{class}/join` | Start class | Yes | 120 a minute | `Instructor\ClassController@join` |
| `GET` | `/instructor/classes/{class}/attendance` | Attendance of a class | Yes | 120 a minute | `Instructor\AttendanceController@show` |
| `PUT` | `/instructor/classes/{class}/attendance/{enrollment}` | Mark one student | Yes | 120 a minute | `Instructor\AttendanceController@mark` |

### Instructor: Grading

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/exams/{exam}` | Exam and its answers | Yes | 120 a minute | `Instructor\GradingController@exam` |
| `GET` | `/instructor/exams/{exam}/paper` | Open the exam paper | Yes | 120 a minute | `Instructor\GradingController@paper` |
| `POST` | `/instructor/exams/{exam}/absent/{enrollment}` | Mark one student absent | Yes | 120 a minute | `Instructor\GradingController@absent` |
| `POST` | `/instructor/exams/{exam}/absent-all` | Mark everyone without an answer absent | Yes | 120 a minute | `Instructor\GradingController@absentAll` |
| `DELETE` | `/instructor/results/{result}/absent` | Undo an absent mark | Yes | 120 a minute | `Instructor\GradingController@undoAbsent` |
| `GET` | `/instructor/assignments/{assignment}` | Assignment and its submissions | Yes | 120 a minute | `Instructor\GradingController@assignment` |
| `GET` | `/instructor/assignments/{assignment}/file` | Open the assignment file | Yes | 120 a minute | `Instructor\GradingController@brief` |
| `GET` | `/instructor/results/{result}/file` | Open a student's file | Yes | 120 a minute | `Instructor\GradingController@file` |
| `PATCH` | `/instructor/results/{result}/grade` | Give marks and feedback | Yes | 120 a minute | `Instructor\GradingController@grade` |

### Instructor: Earnings

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/batch-earnings` | My earnings | Yes | 60 a minute | `Instructor\EarningController@index` |

### Instructor: Profile details

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/details` | My details | Yes | 60 a minute | `ProfileDetailsController@show` |
| `POST` | `/instructor/details` | Save my details | Yes | 20 a minute | `ProfileDetailsController@update` |
| `GET` | `/instructor/details/document` | My ID document | Yes | 30 a minute | `ProfileDetailsController@document` |

### Instructor: Payouts

| Method | Path | What it does | Token | Rate limit | Controller |
|---|---|---|---|---|---|
| `GET` | `/instructor/payouts` | Balance and payout requests | Yes | 60 a minute | `PayoutController@index` |
| `POST` | `/instructor/payouts` | Ask for a payout | Yes | 10 a minute | `PayoutController@store` |
| `POST` | `/instructor/payouts/{payout}/cancel` | Cancel the open request | Yes | 10 a minute | `PayoutController@cancel` |
