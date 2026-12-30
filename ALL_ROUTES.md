# All routes

All 415 routes of the Creative S Academy backend, the same number as `php artisan route:list`.

- **Local address:** `http://127.0.0.1:8000`, then the path.
- **Login column:** `Token` = send `Authorization: Bearer {token}`. `Admin` = logged-in, active admin. `Signed link` = works only with a link the system creates. `Session` = refused unless a user is logged in. `No` = open to everyone.
- **GET routes** also answer `HEAD`.
- **Invoices:** the path is `/invoice/{token}` when `INVOICE_DOMAIN` in `.env` is empty. With a domain it is `https://{domain}/{token}`.

## Contents

| Section | Routes |
|---|---|
| [API: Public](#api-public) | 12 |
| [API: Shared by several user types](#api-shared-by-several-user-types) | 64 |
| [API: Student](#api-student) | 33 |
| [API: Affiliate](#api-affiliate) | 5 |
| [API: Instructor](#api-instructor) | 22 |
| [Admin: Login and account](#admin-login-and-account) | 16 |
| [Admin: People](#admin-people) | 42 |
| [Admin: Courses](#admin-courses) | 42 |
| [Admin: Batches](#admin-batches) | 40 |
| [Admin: Sales](#admin-sales) | 28 |
| [Admin: Payouts](#admin-payouts) | 6 |
| [Admin: Communication and support](#admin-communication-and-support) | 11 |
| [Admin: Live chat](#admin-live-chat) | 37 |
| [Admin: Website](#admin-website) | 12 |
| [Admin: Security](#admin-security) | 4 |
| [Admin: System](#admin-system) | 23 |
| [File upload](#file-upload) | 4 |
| [Invoices](#invoices) | 2 |
| [Media links](#media-links) | 7 |
| [Framework](#framework) | 5 |
| **Total** | **415** |

# Part 1: API routes

Used by the student website, the affiliate and instructor panels and the app. `{type}` is `student`, `affiliate` or `instructor`.

## API: Public

### Public: Website

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 1 | `GET` | `/api/v1/categories` | Categories with their courses | Public | No | - | `Api\CategoryController@index` |
| 2 | `GET` | `/api/v1/certificates/{token}` | A certificate | Public | No | - | `Api\CertificateController@show` |
| 3 | `GET` | `/api/v1/certificates/{token}/download` | Download a certificate | Public | No | `api.certificates.download` | `Api\CertificateController@download` |
| 4 | `GET` | `/api/v1/combos` | Combos on sale | Public | No | - | `Api\ComboController@index` |
| 5 | `GET` | `/api/v1/combos/{combo}` | One combo | Public | No | - | `Api\ComboController@show` |
| 6 | `GET` | `/api/v1/courses` | List or search courses | Public | No | - | `Api\CourseController@index` |
| 7 | `GET` | `/api/v1/courses/{course}` | One course | Public | No | - | `Api\CourseController@show` |
| 8 | `GET` | `/api/v1/home` | Home page content | Public | No | - | `Api\HomeController@index` |
| 9 | `GET` | `/api/v1/payment-accounts` | Where students can send money | Public | No | - | `Api\PaymentController@accounts` |
| 10 | `GET` | `/api/v1/popups` | Active popups | Public | No | - | `Api\PopupController@index` |

### Public: Affiliate link

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 11 | `GET` | `/api/v1/ref/attribution` | Who referred this visitor | Public | No | - | `Api\AffiliateClickController@attribution` |
| 12 | `POST` | `/api/v1/ref/{ref_code}/click` | Record a click on an affiliate link | Public | No | - | `Api\AffiliateClickController@click` |

## API: Shared by several user types

### Shared by several user types: Profile details

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 13 | `GET` | `/api/v1/{type}/details` | My details | Affiliate, Instructor | Token | - | `Api\ProfileDetailsController@show` |
| 14 | `POST` | `/api/v1/{type}/details` | Save my details | Affiliate, Instructor | Token | - | `Api\ProfileDetailsController@update` |
| 15 | `GET` | `/api/v1/{type}/details/document` | My ID document | Affiliate, Instructor | Token | - | `Api\ProfileDetailsController@document` |

### Shared by several user types: Account

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 16 | `GET` | `/api/v1/{type}/devices` | Signed-in devices | Student, Affiliate, Instructor | Token | - | `Api\DeviceController@index` |
| 17 | `GET` | `/api/v1/{type}/me` | The signed-in user | Student, Affiliate, Instructor | Token | - | `Api\AuthController@me` |
| 18 | `PUT` | `/api/v1/{type}/password` | Change the password | Student, Affiliate, Instructor | Token | - | `Api\AccountController@password` |
| 19 | `POST` | `/api/v1/{type}/profile` | Save the profile | Student, Affiliate, Instructor | Token | - | `Api\AccountController@profile` |

### Shared by several user types: Login and sign-up

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 20 | `POST` | `/api/v1/{type}/login` | Log in, step 1 | Student, Affiliate, Instructor | No | - | `Api\AuthController@login` |
| 21 | `POST` | `/api/v1/{type}/login/send-code` | Send the code, step 2 | Student, Affiliate, Instructor | No | - | `Api\AuthController@sendCode` |
| 22 | `POST` | `/api/v1/{type}/login/verify` | Verify the code, step 3 | Student, Affiliate, Instructor | No | - | `Api\AuthController@verify` |
| 23 | `POST` | `/api/v1/{type}/logout` | Log out | Student, Affiliate, Instructor | Token | - | `Api\AuthController@logout` |
| 24 | `POST` | `/api/v1/{type}/register` | Sign up, step 1 | Student, Affiliate, Instructor | No | - | `Api\AuthController@register` |

### Shared by several user types: Notifications

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 25 | `GET` | `/api/v1/{type}/notifications` | Notifications | Student, Affiliate, Instructor | Token | - | `Api\NotificationController@index` |
| 26 | `POST` | `/api/v1/{type}/notifications/read-all` | Mark all as read | Student, Affiliate, Instructor | Token | - | `Api\NotificationController@readAll` |
| 27 | `POST` | `/api/v1/{type}/notifications/{id}/read` | Mark one as read | Student, Affiliate, Instructor | Token | - | `Api\NotificationController@read` |

### Shared by several user types: Reset password

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 28 | `POST` | `/api/v1/{type}/password/reset/complete` | Set the new password, step 4 | Student, Affiliate, Instructor | No | - | `Api\PasswordResetController@complete` |
| 29 | `POST` | `/api/v1/{type}/password/reset/send-code` | Send the code, step 2 | Student, Affiliate, Instructor | No | - | `Api\PasswordResetController@sendCode` |
| 30 | `POST` | `/api/v1/{type}/password/reset/start` | Reset password, step 1 | Student, Affiliate, Instructor | No | - | `Api\PasswordResetController@start` |
| 31 | `POST` | `/api/v1/{type}/password/reset/verify-code` | Verify the code, step 3 | Student, Affiliate, Instructor | No | - | `Api\PasswordResetController@verifyCode` |

### Shared by several user types: Payouts

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 32 | `GET` | `/api/v1/{type}/payouts` | Balance and payout requests | Affiliate, Instructor | Token | - | `Api\PayoutController@index` |
| 33 | `POST` | `/api/v1/{type}/payouts` | Ask for a payout | Affiliate, Instructor | Token | - | `Api\PayoutController@store` |
| 34 | `POST` | `/api/v1/{type}/payouts/{payout}/cancel` | Cancel the open request | Affiliate, Instructor | Token | - | `Api\PayoutController@cancel` |

### Shared by several user types: Support

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 35 | `GET` | `/api/v1/{type}/support/attachments/{attachment}` | Open an attachment | Student, Affiliate, Instructor | Token | - | `Api\SupportTicketController@attachment` |
| 36 | `GET` | `/api/v1/{type}/support/tickets` | My tickets | Student, Affiliate, Instructor | Token | - | `Api\SupportTicketController@index` |
| 37 | `POST` | `/api/v1/{type}/support/tickets` | Open a ticket | Student, Affiliate, Instructor | Token | - | `Api\SupportTicketController@store` |
| 38 | `GET` | `/api/v1/{type}/support/tickets/{ticketNo}` | One ticket and its messages | Student, Affiliate, Instructor | Token | - | `Api\SupportTicketController@show` |
| 39 | `POST` | `/api/v1/{type}/support/tickets/{ticketNo}/close` | Close a ticket | Student, Affiliate, Instructor | Token | - | `Api\SupportTicketController@close` |
| 40 | `POST` | `/api/v1/{type}/support/tickets/{ticketNo}/replies` | Reply to a ticket | Student, Affiliate, Instructor | Token | - | `Api\SupportTicketController@reply` |

### Shared by several user types: Browser notifications

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 41 | `GET` | `/api/v1/{type}/push` | The key to subscribe with | Student, Affiliate, Instructor | Token | - | `Api\PushSubscriptionController@show` |
| 42 | `POST` | `/api/v1/{type}/push/subscribe` | Turn on for this browser | Student, Affiliate, Instructor | Token | - | `Api\PushSubscriptionController@subscribe` |
| 43 | `POST` | `/api/v1/{type}/push/unsubscribe` | Turn off for this browser | Student, Affiliate, Instructor | Token | - | `Api\PushSubscriptionController@unsubscribe` |

### Shared by several user types: Live chat groups

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 44 | `GET` | `/api/v1/{type}/chat/groups` | My chat groups | Student, Affiliate, Instructor | Token | - | `Api\Chat\GroupController@index` |
| 45 | `GET` | `/api/v1/{type}/chat/groups/{group}` | One chat group | Student, Affiliate, Instructor | Token | - | `Api\Chat\GroupController@show` |
| 46 | `POST` | `/api/v1/{type}/chat/groups/{group}` | Edit a group's name, description and picture | Student, Affiliate, Instructor | Token | - | `Api\Chat\GroupController@update` |
| 47 | `PUT` | `/api/v1/{type}/chat/groups/{group}/permissions` | Change what members can do | Student, Affiliate, Instructor | Token | - | `Api\Chat\GroupController@permissions` |
| 48 | `PUT` | `/api/v1/{type}/chat/groups/{group}/mine` | Mute a group or pin it in my list | Student, Affiliate, Instructor | Token | - | `Api\Chat\GroupController@mine` |
| 49 | `POST` | `/api/v1/{type}/chat/groups/{group}/leave` | Leave a group | Student, Affiliate, Instructor | Token | - | `Api\Chat\GroupController@leave` |
| 50 | `GET` | `/api/v1/{type}/chat/groups/{group}/members` | Members of a group | Student, Affiliate, Instructor | Token | - | `Api\Chat\MemberController@index` |
| 51 | `POST` | `/api/v1/{type}/chat/groups/{group}/members/find` | Find a person by email or phone | Student, Affiliate, Instructor | Token | - | `Api\Chat\MemberController@find` |
| 52 | `POST` | `/api/v1/{type}/chat/groups/{group}/members` | Add a member | Student, Affiliate, Instructor | Token | - | `Api\Chat\MemberController@store` |
| 53 | `PUT` | `/api/v1/{type}/chat/groups/{group}/members/{member}/role` | Make or dismiss a group admin | Student, Affiliate, Instructor | Token | - | `Api\Chat\MemberController@role` |
| 54 | `DELETE` | `/api/v1/{type}/chat/groups/{group}/members/{member}` | Remove a member | Student, Affiliate, Instructor | Token | - | `Api\Chat\MemberController@destroy` |

### Shared by several user types: Live chat messages

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 55 | `GET` | `/api/v1/{type}/chat/groups/{group}/messages` | Messages of a group | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@index` |
| 56 | `POST` | `/api/v1/{type}/chat/groups/{group}/messages` | Send a message or an uploaded file | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@store` |
| 57 | `PATCH` | `/api/v1/{type}/chat/groups/{group}/messages/{message}` | Edit my message | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@update` |
| 58 | `DELETE` | `/api/v1/{type}/chat/groups/{group}/messages/{message}` | Delete a message for me or for everyone | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@destroy` |
| 59 | `PUT` | `/api/v1/{type}/chat/groups/{group}/messages/{message}/pin` | Pin or unpin a message | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@pin` |
| 60 | `PUT` | `/api/v1/{type}/chat/groups/{group}/messages/{message}/reaction` | React to a message | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@react` |
| 61 | `PUT` | `/api/v1/{type}/chat/groups/{group}/messages/{message}/star` | Star a message for me | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@star` |
| 62 | `POST` | `/api/v1/{type}/chat/groups/{group}/messages/{message}/forward` | Forward a message to my other groups | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@forward` |
| 63 | `GET` | `/api/v1/{type}/chat/groups/{group}/messages/{message}/info` | Who has read my message, and when | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@info` |
| 64 | `POST` | `/api/v1/{type}/chat/groups/{group}/read` | Mark messages as read | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@read` |
| 65 | `GET` | `/api/v1/{type}/chat/groups/{group}/browse` | Search messages or list media, files, links, voice, starred | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@browse` |

### Shared by several user types: Live chat files

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 66 | `GET` | `/api/v1/{type}/chat/file-types` | Allowed file types and sizes | Student, Affiliate, Instructor | Token | - | `ChatSettingController@fileTypes` |
| 67 | `POST` | `/api/v1/{type}/chat/groups/{group}/uploads` | Start a file upload, step 1 | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@startUploading` |
| 68 | `POST` | `/api/v1/{type}/chat/groups/{group}/uploads/{uploadId}/chunk` | Send one piece, step 2 | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@chunk` |
| 69 | `POST` | `/api/v1/{type}/chat/groups/{group}/uploads/{uploadId}/complete` | Finish the upload, step 3 | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@complete` |
| 70 | `GET` | `/api/v1/{type}/chat/groups/{group}/uploads/{uploadId}/status` | Upload status | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@status` |
| 71 | `GET` | `/api/v1/{type}/chat/groups/{group}/messages/{message}/file` | Open a message's file | Student, Affiliate, Instructor | Token | - | `Api\Chat\MessageController@file` |

### Shared by several user types: Live chat settings and live updates

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 72 | `GET` | `/api/v1/{type}/chat/unread` | Unread chat messages, for the menu | Student, Affiliate, Instructor | Token | - | `ChatSettingController@unread` |
| 73 | `GET` | `/api/v1/{type}/chat/settings` | My chat settings | Student, Affiliate, Instructor | Token | - | `ChatSettingController@show` |
| 74 | `PUT` | `/api/v1/{type}/chat/settings` | Change my chat settings | Student, Affiliate, Instructor | Token | - | `ChatSettingController@update` |
| 75 | `POST` | `/api/v1/{type}/chat/live-auth` | Sign in to many live channels at once | Student, Affiliate, Instructor | Token | - | `ChatSettingController@liveAuth` |
| 76 | `POST` | `/api/v1/{type}/broadcasting/auth` | Sign in to one live channel | Student, Affiliate, Instructor | Token | - | `Illuminate\Broadcasting\BroadcastController@authenticate` |

## API: Student

### Student: Exams and assignments

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 77 | `GET` | `/api/v1/{type}/assignments/{assignmentId}` | One assignment | Student | Token | - | `Api\SubmissionController@assignment` |
| 78 | `POST` | `/api/v1/{type}/assignments/{assignmentId}/submission` | Submit an assignment | Student | Token | - | `Api\SubmissionController@submitAssignment` |
| 79 | `GET` | `/api/v1/{type}/exams/{examId}` | One exam | Student | Token | - | `Api\SubmissionController@exam` |
| 80 | `POST` | `/api/v1/{type}/exams/{examId}/answer` | Send an exam answer | Student | Token | - | `Api\SubmissionController@submitExam` |

### Student: Courses

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 81 | `GET` | `/api/v1/{type}/certificates` | My certificates | Student | Token | - | `Api\StudentCertificateController@index` |
| 82 | `GET` | `/api/v1/{type}/dashboard` | Dashboard | Student | Token | - | `Api\DashboardController@index` |
| 83 | `GET` | `/api/v1/{type}/enrollments` | My courses | Student | Token | - | `Api\EnrollmentController@index` |
| 84 | `POST` | `/api/v1/{type}/enrollments/{enrollmentId}/renew` | Renew access | Student | Token | - | `Api\EnrollmentController@renew` |

### Student: Checkout and payments

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 85 | `POST` | `/api/v1/{type}/checkout/order` | Create the order | Student | Token | - | `Api\CheckoutController@store` |
| 86 | `POST` | `/api/v1/{type}/checkout/quote` | Price preview | Student | Token | - | `Api\CheckoutController@quote` |
| 87 | `GET` | `/api/v1/{type}/orders` | My orders | Student | Token | - | `Api\OrderController@index` |
| 88 | `GET` | `/api/v1/{type}/orders/{orderNo}` | One order | Student | Token | - | `Api\OrderController@show` |
| 89 | `POST` | `/api/v1/{type}/payments` | Submit a payment | Student | Token | - | `Api\PaymentController@store` |
| 90 | `GET` | `/api/v1/{type}/payments` | My payments | Student | Token | - | `Api\PaymentController@index` |

### Student: Videos, resources and classes

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 91 | `POST` | `/api/v1/{type}/classes/{classId}/join` | Join a live class | Student | Token | - | `Api\ClassController@join` |
| 92 | `GET` | `/api/v1/{type}/classes/{classId}/recording` | Play a class recording | Student | Token | - | `Api\ClassController@recording` |
| 93 | `POST` | `/api/v1/{type}/classes/{classId}/recording/complete` | Mark a recording as complete | Student | Token | - | `Api\ClassController@completeRecording` |
| 94 | `POST` | `/api/v1/{type}/classes/{classId}/recording/position` | Save the recording position | Student | Token | - | `Api\ClassController@recordingPosition` |
| 95 | `POST` | `/api/v1/{type}/items/{itemId}/complete` | Mark a video as complete | Student | Token | - | `Api\LearningController@complete` |
| 96 | `GET` | `/api/v1/{type}/items/{itemId}/play` | Play a recorded video | Student | Token | - | `Api\LearningController@play` |
| 97 | `POST` | `/api/v1/{type}/items/{itemId}/position` | Save the video position | Student | Token | - | `Api\LearningController@position` |
| 98 | `GET` | `/api/v1/{type}/items/{itemId}/resource` | Open a resource | Student | Token | - | `Api\LearningController@resource` |

### Student: Course pages

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 99 | `GET` | `/api/v1/{type}/learn/{courseSlug}` | Course home | Student | Token | - | `Api\LearnController@overview` |
| 100 | `GET` | `/api/v1/{type}/learn/{courseSlug}/attendance` | My attendance | Student | Token | - | `Api\LearnController@attendance` |
| 101 | `GET` | `/api/v1/{type}/learn/{courseSlug}/modules/{moduleId}` | One module with its items | Student | Token | - | `Api\LearnController@module` |
| 102 | `GET` | `/api/v1/{type}/learn/{courseSlug}/outline` | Stages, modules and items | Student | Token | - | `Api\LearnController@outline` |
| 103 | `GET` | `/api/v1/{type}/learn/{courseSlug}/resources` | Resources | Student | Token | - | `Api\LearnController@resources` |
| 104 | `GET` | `/api/v1/{type}/learn/{courseSlug}/results` | My results | Student | Token | - | `Api\LearnController@results` |
| 105 | `GET` | `/api/v1/{type}/learn/{courseSlug}/schedule` | Schedule | Student | Token | - | `Api\LearnController@schedule` |

### Student: File upload

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 106 | `POST` | `/api/v1/{type}/uploads` | Start an upload, step 1 | Student | Token | - | `Api\StudentUploadController@initiate` |
| 107 | `POST` | `/api/v1/{type}/uploads/{uploadId}/chunk` | Send one piece, step 2 | Student | Token | - | `Api\StudentUploadController@chunk` |
| 108 | `POST` | `/api/v1/{type}/uploads/{uploadId}/complete` | Finish the upload, step 3 | Student | Token | - | `Api\StudentUploadController@complete` |
| 109 | `GET` | `/api/v1/{type}/uploads/{uploadId}/status` | Upload status | Student | Token | - | `Api\StudentUploadController@status` |

## API: Affiliate

### Affiliate: Referrals and earnings

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 110 | `GET` | `/api/v1/{type}/commission-rate` | Commission rules | Affiliate | Token | - | `Api\Affiliate\CommissionRateController@show` |
| 111 | `GET` | `/api/v1/{type}/earnings` | Commissions | Affiliate | Token | - | `Api\Affiliate\EarningController@index` |
| 112 | `GET` | `/api/v1/{type}/earnings/{commission}` | One commission | Affiliate | Token | - | `Api\Affiliate\EarningController@show` |
| 113 | `GET` | `/api/v1/{type}/referrals` | Clicks and sign-ups | Affiliate | Token | - | `Api\Affiliate\ReferralController@index` |
| 114 | `GET` | `/api/v1/{type}/share` | Courses and combos to share | Affiliate | Token | - | `Api\Affiliate\ShareController@show` |

## API: Instructor

### Instructor: Grading

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 115 | `GET` | `/api/v1/{type}/assignments/{assignment}` | Assignment and its submissions | Instructor | Token | - | `Api\Instructor\GradingController@assignment` |
| 116 | `GET` | `/api/v1/{type}/assignments/{assignment}/file` | Open the assignment file | Instructor | Token | - | `Api\Instructor\GradingController@brief` |
| 117 | `GET` | `/api/v1/{type}/exams/{exam}` | Exam and its answers | Instructor | Token | - | `Api\Instructor\GradingController@exam` |
| 118 | `POST` | `/api/v1/{type}/exams/{exam}/absent-all` | Mark everyone without an answer absent | Instructor | Token | - | `Api\Instructor\GradingController@absentAll` |
| 119 | `POST` | `/api/v1/{type}/exams/{exam}/absent/{enrollment}` | Mark one student absent | Instructor | Token | - | `Api\Instructor\GradingController@absent` |
| 120 | `GET` | `/api/v1/{type}/exams/{exam}/paper` | Open the exam paper | Instructor | Token | - | `Api\Instructor\GradingController@paper` |
| 121 | `DELETE` | `/api/v1/{type}/results/{result}/absent` | Undo an absent mark | Instructor | Token | - | `Api\Instructor\GradingController@undoAbsent` |
| 122 | `GET` | `/api/v1/{type}/results/{result}/file` | Open a student's file | Instructor | Token | - | `Api\Instructor\GradingController@file` |
| 123 | `PATCH` | `/api/v1/{type}/results/{result}/grade` | Give marks and feedback | Instructor | Token | - | `Api\Instructor\GradingController@grade` |

### Instructor: Earnings

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 124 | `GET` | `/api/v1/{type}/batch-earnings` | My earnings | Instructor | Token | - | `Api\Instructor\EarningController@index` |

### Instructor: Dashboard and batches

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 125 | `GET` | `/api/v1/{type}/batches` | My batches | Instructor | Token | - | `Api\Instructor\BatchController@index` |
| 126 | `GET` | `/api/v1/{type}/batches/{code}` | Batch overview | Instructor | Token | - | `Api\Instructor\BatchController@show` |
| 127 | `GET` | `/api/v1/{type}/batches/{code}/assignments` | Assignments they grade | Instructor | Token | - | `Api\Instructor\BatchController@assignments` |
| 128 | `GET` | `/api/v1/{type}/batches/{code}/classes` | Class schedule | Instructor | Token | - | `Api\Instructor\BatchController@classes` |
| 129 | `GET` | `/api/v1/{type}/batches/{code}/exams` | Exams they grade | Instructor | Token | - | `Api\Instructor\BatchController@exams` |
| 130 | `GET` | `/api/v1/{type}/batches/{code}/fund` | Instructor fund | Instructor | Token | - | `Api\Instructor\BatchController@fund` |
| 131 | `GET` | `/api/v1/{type}/batches/{code}/fund/payments` | Payments into the fund | Instructor | Token | - | `Api\Instructor\BatchController@fundPayments` |
| 132 | `GET` | `/api/v1/{type}/batches/{code}/students` | Students | Instructor | Token | - | `Api\Instructor\BatchController@students` |
| 133 | `GET` | `/api/v1/{type}/home` | Dashboard | Instructor | Token | - | `Api\Instructor\HomeController@show` |

### Instructor: Classes and attendance

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 134 | `GET` | `/api/v1/{type}/classes/{class}/attendance` | Attendance of a class | Instructor | Token | - | `Api\Instructor\AttendanceController@show` |
| 135 | `PUT` | `/api/v1/{type}/classes/{class}/attendance/{enrollment}` | Mark one student | Instructor | Token | - | `Api\Instructor\AttendanceController@mark` |
| 136 | `GET` | `/api/v1/{type}/classes/{class}/join` | Start class | Instructor | Token | - | `Api\Instructor\ClassController@join` |

# Part 2: Web routes

The admin panel (Blade pages) and the links Laravel opens directly.

## Admin: Login and account

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 137 | `ANY` | `/` | Redirects to the dashboard | Admin | - | `Illuminate\Routing\RedirectController` |
| 138 | `GET` | `/login` | Login page | No | `admin.login` | `Admin\Auth\LoginController@show` |
| 139 | `POST` | `/login` | Check login and password, step 1 | No | - | `Admin\Auth\LoginController@store` |
| 140 | `POST` | `/login/cancel` | Cancel the login and start again | No | `admin.login.cancel` | `Admin\Auth\LoginController@cancel` |
| 141 | `GET` | `/login/devices` | Choose which old device to sign out when the device limit is reached | No | `admin.login.devices` | `Admin\Auth\LoginController@devices` |
| 142 | `POST` | `/login/devices` | Sign out the chosen device and continue | No | `admin.login.devices.choose` | `Admin\Auth\LoginController@chooseDevice` |
| 143 | `POST` | `/login/send-code` | Send the login code, step 2 | No | `admin.login.send-code` | `Admin\Auth\LoginController@sendCode` |
| 144 | `GET` | `/login/verify` | Page to enter the login code | No | `admin.login.verify` | `Admin\Auth\LoginController@verifyPage` |
| 145 | `POST` | `/login/verify` | Check the login code, step 3 | No | `admin.login.verify.submit` | `Admin\Auth\LoginController@verify` |
| 146 | `POST` | `/logout` | Log out | Admin | `admin.logout` | `Admin\Auth\LoginController@destroy` |
| 147 | `GET` | `/account/devices` | The admin's own devices | Admin | `admin.account.devices` | `Admin\AccountController@devices` |
| 148 | `POST` | `/account/devices/revoke` | Sign out another device (current password needed) | Admin | `admin.account.devices.revoke` | `Admin\AccountController@revokeDevice` |
| 149 | `PUT` | `/account/password` | Change own password | Admin | `admin.account.password` | `Admin\AccountController@updatePassword` |
| 150 | `GET` | `/account/profile` | Own profile page | Admin | `admin.account.profile` | `Admin\AccountController@profile` |
| 151 | `PUT` | `/account/profile` | Save own profile | Admin | `admin.account.profile.update` | `Admin\AccountController@updateProfile` |
| 152 | `GET` | `/dashboard` | Dashboard | Admin | `admin.dashboard` | `Admin\DashboardController@index` |

## Admin: People

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 153 | `GET` | `/people/affiliates` | Affiliate list | Admin | `admin.affiliates.index` | `Admin\People\Affiliate\AffiliateController@index` |
| 154 | `POST` | `/people/affiliates` | Create an affiliate | Admin | `admin.affiliates.store` | `Admin\People\Affiliate\AffiliateController@store` |
| 155 | `GET` | `/people/affiliates/create` | New affiliate form | Admin | `admin.affiliates.create` | `Admin\People\Affiliate\AffiliateController@create` |
| 156 | `GET` | `/people/affiliates/{affiliate}` | One affiliate's page | Admin | `admin.affiliates.show` | `Admin\People\Affiliate\AffiliateController@show` |
| 157 | `POST` | `/people/affiliates/{affiliate}/account/force-logout` | Sign out of all devices; the next login needs a code | Admin | `admin.affiliates.account.force-logout` | `Admin\People\Affiliate\AffiliateActionController@forceLogout` |
| 158 | `POST` | `/people/affiliates/{affiliate}/account/logout` | Sign the affiliate out of all devices | Admin | `admin.affiliates.account.logout` | `Admin\People\Affiliate\AffiliateActionController@logout` |
| 159 | `PUT` | `/people/affiliates/{affiliate}/account/password` | Set a new password and sign out everywhere | Admin | `admin.affiliates.account.password` | `Admin\People\Affiliate\AffiliateActionController@password` |
| 160 | `PATCH` | `/people/affiliates/{affiliate}/account/reactivate` | Let the affiliate sign in again | Admin | `admin.affiliates.account.reactivate` | `Admin\People\Affiliate\AffiliateActionController@reactivate` |
| 161 | `PATCH` | `/people/affiliates/{affiliate}/account/suspend` | Suspend the account and sign it out everywhere | Admin | `admin.affiliates.account.suspend` | `Admin\People\Affiliate\AffiliateActionController@suspend` |
| 162 | `PATCH` | `/people/affiliates/{affiliate}/approve` | Approve a pending affiliate | Admin | `admin.affiliates.approve` | `Admin\People\Affiliate\AffiliateController@approve` |
| 163 | `PATCH` | `/people/affiliates/{affiliate}/details/{section}` | Save one section of the profile details | Admin | `admin.affiliates.details` | `Admin\People\Affiliate\AffiliateDetailsController@update` |
| 164 | `GET` | `/people/affiliates/{affiliate}/id-document` | Open the ID document | Admin | `admin.affiliates.document` | `Admin\People\Affiliate\AffiliateController@document` |
| 165 | `PATCH` | `/people/affiliates/{affiliate}/reactivate` | Reactivate a suspended affiliate | Admin | `admin.affiliates.reactivate` | `Admin\People\Affiliate\AffiliateController@reactivate` |
| 166 | `PATCH` | `/people/affiliates/{affiliate}/reject` | Reject a pending affiliate | Admin | `admin.affiliates.reject` | `Admin\People\Affiliate\AffiliateController@reject` |
| 167 | `PATCH` | `/people/affiliates/{affiliate}/suspend` | Suspend an approved affiliate | Admin | `admin.affiliates.suspend` | `Admin\People\Affiliate\AffiliateController@suspend` |
| 168 | `GET` | `/people/instructors` | Instructor list | Admin | `admin.instructors.index` | `Admin\People\Instructor\InstructorController@index` |
| 169 | `POST` | `/people/instructors` | Create an instructor | Admin | `admin.instructors.store` | `Admin\People\Instructor\InstructorController@store` |
| 170 | `GET` | `/people/instructors/create` | New instructor form | Admin | `admin.instructors.create` | `Admin\People\Instructor\InstructorController@create` |
| 171 | `GET` | `/people/instructors/{instructor}` | One instructor's page | Admin | `admin.instructors.show` | `Admin\People\Instructor\InstructorController@show` |
| 172 | `POST` | `/people/instructors/{instructor}/account/force-logout` | Sign out of all devices; the next login needs a code | Admin | `admin.instructors.account.force-logout` | `Admin\People\Instructor\InstructorActionController@forceLogout` |
| 173 | `POST` | `/people/instructors/{instructor}/account/logout` | Sign the instructor out of all devices | Admin | `admin.instructors.account.logout` | `Admin\People\Instructor\InstructorActionController@logout` |
| 174 | `PUT` | `/people/instructors/{instructor}/account/password` | Set a new password and sign out everywhere | Admin | `admin.instructors.account.password` | `Admin\People\Instructor\InstructorActionController@password` |
| 175 | `PATCH` | `/people/instructors/{instructor}/account/reactivate` | Let the instructor sign in again | Admin | `admin.instructors.account.reactivate` | `Admin\People\Instructor\InstructorActionController@reactivate` |
| 176 | `PATCH` | `/people/instructors/{instructor}/account/suspend` | Suspend the account and sign it out everywhere | Admin | `admin.instructors.account.suspend` | `Admin\People\Instructor\InstructorActionController@suspend` |
| 177 | `PATCH` | `/people/instructors/{instructor}/approve` | Approve a pending instructor | Admin | `admin.instructors.approve` | `Admin\People\Instructor\InstructorController@approve` |
| 178 | `GET` | `/people/instructors/{instructor}/batches/{batch}` | One of the instructor's batches: their classes and money | Admin | `admin.instructors.batch` | `Admin\People\Instructor\InstructorController@batch` |
| 179 | `PATCH` | `/people/instructors/{instructor}/details/{section}` | Save one section of the profile details | Admin | `admin.instructors.details` | `Admin\People\Instructor\InstructorDetailsController@update` |
| 180 | `GET` | `/people/instructors/{instructor}/id-document` | Open the ID document | Admin | `admin.instructors.document` | `Admin\People\Instructor\InstructorController@document` |
| 181 | `PATCH` | `/people/instructors/{instructor}/reactivate` | Reactivate a suspended instructor | Admin | `admin.instructors.reactivate` | `Admin\People\Instructor\InstructorController@reactivate` |
| 182 | `PATCH` | `/people/instructors/{instructor}/reject` | Reject a pending instructor | Admin | `admin.instructors.reject` | `Admin\People\Instructor\InstructorController@reject` |
| 183 | `PATCH` | `/people/instructors/{instructor}/suspend` | Suspend an approved instructor | Admin | `admin.instructors.suspend` | `Admin\People\Instructor\InstructorController@suspend` |
| 184 | `GET` | `/people/students` | Student list | Admin | `admin.students.index` | `Admin\People\Student\StudentController@index` |
| 185 | `POST` | `/people/students` | Create a student | Admin | `admin.students.store` | `Admin\People\Student\StudentController@store` |
| 186 | `GET` | `/people/students/create` | New student form | Admin | `admin.students.create` | `Admin\People\Student\StudentController@create` |
| 187 | `GET` | `/people/students/search` | Search active students (JSON) | Admin | `admin.students.search` | `Admin\People\Student\StudentController@search` |
| 188 | `GET` | `/people/students/{student}` | One student's page | Admin | `admin.students.show` | `Admin\People\Student\StudentController@show` |
| 189 | `PUT` | `/people/students/{student}` | Save the student's profile | Admin | `admin.students.update` | `Admin\People\Student\StudentController@update` |
| 190 | `POST` | `/people/students/{student}/force-logout` | Sign out of all devices; the next login needs a code | Admin | `admin.students.force-logout` | `Admin\People\Student\StudentActionController@forceLogout` |
| 191 | `POST` | `/people/students/{student}/logout` | Sign the student out of all devices | Admin | `admin.students.logout` | `Admin\People\Student\StudentActionController@logout` |
| 192 | `PUT` | `/people/students/{student}/password` | Set a new password and sign out everywhere | Admin | `admin.students.password` | `Admin\People\Student\StudentActionController@password` |
| 193 | `PATCH` | `/people/students/{student}/reactivate` | Let the student sign in again | Admin | `admin.students.reactivate` | `Admin\People\Student\StudentActionController@reactivate` |
| 194 | `PATCH` | `/people/students/{student}/suspend` | Suspend the account and sign it out everywhere | Admin | `admin.students.suspend` | `Admin\People\Student\StudentActionController@suspend` |

## Admin: Courses

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 195 | `GET` | `/courses` | Course list | Admin | `admin.courses.index` | `Admin\Course\CourseController@index` |
| 196 | `POST` | `/courses` | Create a course | Admin | `admin.courses.store` | `Admin\Course\CourseController@store` |
| 197 | `GET` | `/courses/create` | New course form | Admin | `admin.courses.create` | `Admin\Course\CourseController@create` |
| 198 | `GET` | `/courses/upload-content` | Video and content library | Admin | `admin.library.content.index` | `Admin\Course\CourseContentController@index` |
| 199 | `POST` | `/courses/upload-content` | Add content to the library | Admin | `admin.library.content.store` | `Admin\Course\CourseContentController@store` |
| 200 | `PUT` | `/courses/upload-content/{content}` | Save content details | Admin | `admin.library.content.update` | `Admin\Course\CourseContentController@update` |
| 201 | `DELETE` | `/courses/upload-content/{content}` | Delete content | Admin | `admin.library.content.destroy` | `Admin\Course\CourseContentController@destroy` |
| 202 | `GET` | `/courses/upload-content/{content}/file` | Open the content file | Admin | `admin.library.content.file` | `ContentFileController` |
| 203 | `GET` | `/courses/upload-resource` | Resource library | Admin | `admin.library.resources.index` | `Admin\Course\CourseResourceController@index` |
| 204 | `POST` | `/courses/upload-resource` | Add a resource | Admin | `admin.library.resources.store` | `Admin\Course\CourseResourceController@store` |
| 205 | `PUT` | `/courses/upload-resource/{resource}` | Save a resource | Admin | `admin.library.resources.update` | `Admin\Course\CourseResourceController@update` |
| 206 | `DELETE` | `/courses/upload-resource/{resource}` | Delete a resource | Admin | `admin.library.resources.destroy` | `Admin\Course\CourseResourceController@destroy` |
| 207 | `GET` | `/courses/upload-resource/{resource}/file` | Open the resource file | Admin | `admin.library.resources.file` | `Admin\Course\CourseResourceController@file` |
| 208 | `GET` | `/courses/{course}` | One course with everything in it | Admin | `admin.courses.show` | `Admin\Course\CourseController@show` |
| 209 | `PUT` | `/courses/{course}` | Save a course | Admin | `admin.courses.update` | `Admin\Course\CourseController@update` |
| 210 | `DELETE` | `/courses/{course}` | Delete a course (soft delete; buyers keep their data) | Admin | `admin.courses.destroy` | `Admin\Course\CourseController@destroy` |
| 211 | `POST` | `/courses/{course}/curricula` | Add a curriculum stage to a course | Admin | `admin.curricula.store` | `Admin\Course\CourseCurriculumController@store` |
| 212 | `GET` | `/courses/{course}/edit` | Edit course form | Admin | `admin.courses.edit` | `Admin\Course\CourseController@edit` |
| 213 | `POST` | `/courses/{course}/faqs` | Add a FAQ to a course | Admin | `admin.faqs.store` | `Admin\Course\CourseFaqController@store` |
| 214 | `POST` | `/courses/{course}/outcomes` | Add a learning outcome to a course | Admin | `admin.outcomes.store` | `Admin\Course\CourseLearningOutcomeController@store` |
| 215 | `POST` | `/courses/{course}/prices` | Add a price to a course | Admin | `admin.prices.store` | `Admin\Course\CoursePriceController@store` |
| 216 | `GET` | `/course-categories` | Category list | Admin | `admin.categories.index` | `Admin\Course\CourseCategoryController@index` |
| 217 | `POST` | `/course-categories` | Create a category | Admin | `admin.categories.store` | `Admin\Course\CourseCategoryController@store` |
| 218 | `PUT` | `/course-categories/{category}` | Save a category | Admin | `admin.categories.update` | `Admin\Course\CourseCategoryController@update` |
| 219 | `DELETE` | `/course-categories/{category}` | Delete a category | Admin | `admin.categories.destroy` | `Admin\Course\CourseCategoryController@destroy` |
| 220 | `PUT` | `/curricula/{curriculum}` | Save a curriculum stage | Admin | `admin.curricula.update` | `Admin\Course\CourseCurriculumController@update` |
| 221 | `DELETE` | `/curricula/{curriculum}` | Delete a curriculum stage | Admin | `admin.curricula.destroy` | `Admin\Course\CourseCurriculumController@destroy` |
| 222 | `POST` | `/curricula/{curriculum}/modules` | Add a module to a curriculum stage | Admin | `admin.modules.store` | `Admin\Course\CourseModuleController@store` |
| 223 | `PUT` | `/modules/{module}` | Save a module | Admin | `admin.modules.update` | `Admin\Course\CourseModuleController@update` |
| 224 | `DELETE` | `/modules/{module}` | Delete a module | Admin | `admin.modules.destroy` | `Admin\Course\CourseModuleController@destroy` |
| 225 | `POST` | `/modules/{module}/items` | Add an item to a module | Admin | `admin.items.store` | `Admin\Course\CourseModuleItemController@store` |
| 226 | `PUT` | `/items/{item}` | Save a module item | Admin | `admin.items.update` | `Admin\Course\CourseModuleItemController@update` |
| 227 | `DELETE` | `/items/{item}` | Delete a module item | Admin | `admin.items.destroy` | `Admin\Course\CourseModuleItemController@destroy` |
| 228 | `POST` | `/prices/{price}/rules` | Add a payment rule to a price | Admin | `admin.rules.store` | `Admin\Course\CoursePaymentRuleController@store` |
| 229 | `PUT` | `/rules/{rule}` | Save a payment rule | Admin | `admin.rules.update` | `Admin\Course\CoursePaymentRuleController@update` |
| 230 | `DELETE` | `/rules/{rule}` | Delete a payment rule | Admin | `admin.rules.destroy` | `Admin\Course\CoursePaymentRuleController@destroy` |
| 231 | `PUT` | `/faqs/{faq}` | Save a FAQ | Admin | `admin.faqs.update` | `Admin\Course\CourseFaqController@update` |
| 232 | `DELETE` | `/faqs/{faq}` | Delete a FAQ | Admin | `admin.faqs.destroy` | `Admin\Course\CourseFaqController@destroy` |
| 233 | `PUT` | `/outcomes/{outcome}` | Save a learning outcome | Admin | `admin.outcomes.update` | `Admin\Course\CourseLearningOutcomeController@update` |
| 234 | `DELETE` | `/outcomes/{outcome}` | Delete a learning outcome | Admin | `admin.outcomes.destroy` | `Admin\Course\CourseLearningOutcomeController@destroy` |
| 235 | `PUT` | `/reviews/{review}` | Save a course review | Admin | `admin.reviews.update` | `Admin\Course\CourseReviewController@update` |
| 236 | `DELETE` | `/reviews/{review}` | Delete a course review | Admin | `admin.reviews.destroy` | `Admin\Course\CourseReviewController@destroy` |

## Admin: Batches

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 237 | `GET` | `/batches` | Batch list | Admin | `admin.batches.index` | `Admin\Batch\BatchController@index` |
| 238 | `POST` | `/batches` | Create a batch | Admin | `admin.batches.store` | `Admin\Batch\BatchController@store` |
| 239 | `GET` | `/batches/create` | New batch form | Admin | `admin.batches.create` | `Admin\Batch\BatchController@create` |
| 240 | `GET` | `/batches/{batch}` | One batch's page | Admin | `admin.batches.show` | `Admin\Batch\BatchController@show` |
| 241 | `PUT` | `/batches/{batch}` | Save a batch | Admin | `admin.batches.update` | `Admin\Batch\BatchController@update` |
| 242 | `DELETE` | `/batches/{batch}` | Delete a batch (only without classes, exams or assignments) | Admin | `admin.batches.destroy` | `Admin\Batch\BatchController@destroy` |
| 243 | `POST` | `/batches/{batch}/assignments` | Add an assignment to a batch | Admin | `admin.batch-assignments.store` | `Admin\Batch\BatchAssignmentController@store` |
| 244 | `POST` | `/batches/{batch}/classes` | Add a class to a batch | Admin | `admin.batch-classes.store` | `Admin\Batch\BatchClassController@store` |
| 245 | `GET` | `/batches/{batch}/edit` | Edit batch form | Admin | `admin.batches.edit` | `Admin\Batch\BatchController@edit` |
| 246 | `POST` | `/batches/{batch}/exams` | Add an exam to a batch | Admin | `admin.batch-exams.store` | `Admin\Batch\BatchExamController@store` |
| 247 | `POST` | `/batches/{batch}/settlements` | Settle an instructor's money for a batch | Admin | `admin.batch-settlements.store` | `Admin\Batch\InstructorFundController@store` |
| 248 | `PUT` | `/batch-classes/{schedule}` | Save a class | Admin | `admin.batch-classes.update` | `Admin\Batch\BatchClassController@update` |
| 249 | `DELETE` | `/batch-classes/{schedule}` | Delete a class | Admin | `admin.batch-classes.destroy` | `Admin\Batch\BatchClassController@destroy` |
| 250 | `GET` | `/batch-classes/{schedule}/attendance` | Attendance list of a class | Admin | `admin.batch-classes.attendance` | `Admin\Batch\AttendanceController@show` |
| 251 | `PUT` | `/batch-classes/{schedule}/attendance/{enrollment}` | Set one student's attendance | Admin | `admin.batch-classes.attendance.mark` | `Admin\Batch\AttendanceController@mark` |
| 252 | `PATCH` | `/batch-classes/{schedule}/held` | Mark a class as held, or undo it | Admin | `admin.batch-classes.held` | `Admin\Batch\BatchClassController@held` |
| 253 | `PUT` | `/batch-exams/{exam}` | Save an exam | Admin | `admin.batch-exams.update` | `Admin\Batch\BatchExamController@update` |
| 254 | `DELETE` | `/batch-exams/{exam}` | Delete an exam | Admin | `admin.batch-exams.destroy` | `Admin\Batch\BatchExamController@destroy` |
| 255 | `POST` | `/batch-exams/{exam}/absent-all` | Mark everyone without an answer absent | Admin | `admin.batch-exams.absent-all` | `Admin\Batch\SubmissionController@absentAll` |
| 256 | `POST` | `/batch-exams/{exam}/absent/{enrollment}` | Mark one student absent | Admin | `admin.batch-exams.absent` | `Admin\Batch\SubmissionController@absent` |
| 257 | `GET` | `/batch-exams/{exam}/answers` | Students' answers and marks | Admin | `admin.batch-exams.answers` | `Admin\Batch\SubmissionController@exam` |
| 258 | `GET` | `/batch-exams/{exam}/paper` | Open the exam paper | Admin | `admin.batch-exams.paper` | `Admin\Batch\BatchExamController@paper` |
| 259 | `PATCH` | `/batch-exams/{exam}/result` | Publish or hide the result | Admin | `admin.batch-exams.result` | `Admin\Batch\BatchExamController@result` |
| 260 | `PUT` | `/batch-assignments/{assignment}` | Save an assignment | Admin | `admin.batch-assignments.update` | `Admin\Batch\BatchAssignmentController@update` |
| 261 | `DELETE` | `/batch-assignments/{assignment}` | Delete an assignment | Admin | `admin.batch-assignments.destroy` | `Admin\Batch\BatchAssignmentController@destroy` |
| 262 | `GET` | `/batch-assignments/{assignment}/file` | Open the assignment file | Admin | `admin.batch-assignments.file` | `Admin\Batch\BatchAssignmentController@file` |
| 263 | `GET` | `/batch-assignments/{assignment}/submissions` | Students' submissions and marks | Admin | `admin.batch-assignments.submissions` | `Admin\Batch\SubmissionController@assignment` |
| 264 | `DELETE` | `/results/{result}/absent` | Remove an absent mark | Admin | `admin.results.absent.destroy` | `Admin\Batch\SubmissionController@undoAbsent` |
| 265 | `GET` | `/results/{result}/file` | Open the student's submitted file | Admin | `admin.results.file` | `Admin\Batch\SubmissionController@file` |
| 266 | `PATCH` | `/results/{result}/grade` | Save marks and feedback | Admin | `admin.results.grade` | `Admin\Batch\SubmissionController@grade` |
| 267 | `GET` | `/enrollments/{enrollment}` | One enrollment's page | Admin | `admin.enrollments.show` | `Admin\Batch\EnrollmentController@show` |
| 268 | `POST` | `/enrollments/{enrollment}/extend` | Give more access time | Admin | `admin.enrollments.extend` | `Admin\Batch\EnrollmentController@extend` |
| 269 | `POST` | `/enrollments/{enrollment}/items/{item}/excuse` | Excuse an item so it doesn't count against progress | Admin | `admin.enrollments.excuse` | `Admin\Batch\EnrollmentController@excuse` |
| 270 | `DELETE` | `/enrollments/{enrollment}/items/{item}/excuse` | Remove the excuse | Admin | `admin.enrollments.unexcuse` | `Admin\Batch\EnrollmentController@unexcuse` |
| 271 | `GET` | `/certificates` | Certificate list | Admin | `admin.certificates.index` | `Admin\Batch\CertificateController@index` |
| 272 | `GET` | `/certificates/{certificate}` | One certificate | Admin | `admin.certificates.show` | `Admin\Batch\CertificateController@show` |
| 273 | `PATCH` | `/certificates/{certificate}/name` | Change the name on a certificate | Admin | `admin.certificates.rename` | `Admin\Batch\CertificateController@rename` |
| 274 | `POST` | `/certificates/{certificate}/reject` | Reject a certificate; its page and PDF stop opening | Admin | `admin.certificates.reject` | `Admin\Batch\CertificateController@reject` |
| 275 | `DELETE` | `/certificates/{certificate}/reject` | Restore a rejected certificate | Admin | `admin.certificates.restore` | `Admin\Batch\CertificateController@restore` |
| 276 | `POST` | `/certificates/{certificate}/resend` | Send the certificate again by email or SMS | Admin | `admin.certificates.resend` | `Admin\Batch\CertificateController@resend` |

## Admin: Sales

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 277 | `GET` | `/orders` | Order list | Admin | `admin.orders.index` | `Admin\Sales\OrderController@index` |
| 278 | `POST` | `/orders` | Create an order for a student | Admin | `admin.orders.store` | `Admin\Sales\OrderController@store` |
| 279 | `GET` | `/orders/create` | New order form | Admin | `admin.orders.create` | `Admin\Sales\OrderController@create` |
| 280 | `POST` | `/orders/quote` | Calculate the bill before ordering (JSON, saves nothing) | Admin | `admin.orders.quote` | `Admin\Sales\OrderController@quote` |
| 281 | `GET` | `/orders/{order}` | One order with its dues and payments | Admin | `admin.orders.show` | `Admin\Sales\OrderController@show` |
| 282 | `GET` | `/payments` | Payment list | Admin | `admin.payments.index` | `Admin\Sales\PaymentVerificationController@index` |
| 283 | `POST` | `/payments` | Record a payment | Admin | `admin.payments.store` | `Admin\Sales\RecordPaymentController@store` |
| 284 | `GET` | `/payments/create` | Record payment form | Admin | `admin.payments.create` | `Admin\Sales\RecordPaymentController@create` |
| 285 | `GET` | `/payments/{payment}` | One payment | Admin | `admin.payments.show` | `Admin\Sales\PaymentVerificationController@show` |
| 286 | `PATCH` | `/payments/{payment}/reject` | Reject a payment | Admin | `admin.payments.reject` | `Admin\Sales\PaymentVerificationController@reject` |
| 287 | `PATCH` | `/payments/{payment}/verify` | Verify a payment | Admin | `admin.payments.verify` | `Admin\Sales\PaymentVerificationController@verify` |
| 288 | `GET` | `/payment-accounts` | Payment account list | Admin | `admin.payment-accounts.index` | `Admin\Sales\PaymentAccountController@index` |
| 289 | `POST` | `/payment-accounts` | Add a payment account | Admin | `admin.payment-accounts.store` | `Admin\Sales\PaymentAccountController@store` |
| 290 | `PUT` | `/payment-accounts/{account}` | Save a payment account | Admin | `admin.payment-accounts.update` | `Admin\Sales\PaymentAccountController@update` |
| 291 | `DELETE` | `/payment-accounts/{account}` | Delete a payment account (only without payments) | Admin | `admin.payment-accounts.destroy` | `Admin\Sales\PaymentAccountController@destroy` |
| 292 | `PATCH` | `/payment-accounts/{account}/toggle` | Show or hide a payment account for students | Admin | `admin.payment-accounts.toggle` | `Admin\Sales\PaymentAccountController@toggle` |
| 293 | `GET` | `/combos` | Combo list | Admin | `admin.combos.index` | `Admin\Sales\PaymentComboController@index` |
| 294 | `POST` | `/combos` | Create a combo | Admin | `admin.combos.store` | `Admin\Sales\PaymentComboController@store` |
| 295 | `GET` | `/combos/create` | New combo form | Admin | `admin.combos.create` | `Admin\Sales\PaymentComboController@create` |
| 296 | `PUT` | `/combos/{combo}` | Save a combo | Admin | `admin.combos.update` | `Admin\Sales\PaymentComboController@update` |
| 297 | `DELETE` | `/combos/{combo}` | Delete a combo (only if never ordered) | Admin | `admin.combos.destroy` | `Admin\Sales\PaymentComboController@destroy` |
| 298 | `GET` | `/combos/{combo}/edit` | Edit combo form | Admin | `admin.combos.edit` | `Admin\Sales\PaymentComboController@edit` |
| 299 | `GET` | `/vouchers` | Voucher list | Admin | `admin.vouchers.index` | `Admin\Sales\PaymentVoucherController@index` |
| 300 | `POST` | `/vouchers` | Create a voucher | Admin | `admin.vouchers.store` | `Admin\Sales\PaymentVoucherController@store` |
| 301 | `DELETE` | `/vouchers/{voucher}` | Delete an unused voucher | Admin | `admin.vouchers.destroy` | `Admin\Sales\PaymentVoucherController@destroy` |
| 302 | `PATCH` | `/vouchers/{voucher}/cancel` | Cancel an active, unused voucher | Admin | `admin.vouchers.cancel` | `Admin\Sales\PaymentVoucherController@cancel` |
| 303 | `POST` | `/vouchers/{voucher}/resend` | Email the voucher again | Admin | `admin.vouchers.resend` | `Admin\Sales\PaymentVoucherController@resend` |
| 304 | `POST` | `/invoices/{invoice}/resend` | Send the invoice again by email or SMS | Admin | `admin.invoices.resend` | `Admin\Sales\InvoiceController@resend` |

## Admin: Payouts

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 305 | `GET` | `/payout/requests` | Payout request list | Admin | `admin.payout-requests.index` | `Admin\Payout\PayoutRequestController@index` |
| 306 | `GET` | `/payout/requests/{type}/{payout}` | One payout request | Admin | `admin.payout-requests.show` | `Admin\Payout\PayoutRequestController@show` |
| 307 | `PATCH` | `/payout/requests/{type}/{payout}/pay` | Mark as paid, with the TrxID | Admin | `admin.payout-requests.pay` | `Admin\Payout\PayoutDecisionController@pay` |
| 308 | `PATCH` | `/payout/requests/{type}/{payout}/reject` | Reject; the money returns to their balance | Admin | `admin.payout-requests.reject` | `Admin\Payout\PayoutDecisionController@reject` |
| 309 | `GET` | `/payout/settings` | Payout settings page | Admin | `admin.payout-settings.edit` | `Admin\Payout\PayoutSettingController@edit` |
| 310 | `PUT` | `/payout/settings` | Save payout settings | Admin | `admin.payout-settings.update` | `Admin\Payout\PayoutSettingController@update` |

## Admin: Communication and support

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 311 | `GET` | `/communication/email` | Write email page | Admin | `admin.communication.email.create` | `Admin\Communication\EmailComposerController@create` |
| 312 | `POST` | `/communication/email` | Send an email | Admin | `admin.communication.email.send` | `Admin\Communication\EmailComposerController@send` |
| 313 | `POST` | `/communication/email/image` | Upload an image for an email | Admin | `admin.communication.email.image` | `Admin\Communication\EmailComposerController@uploadImage` |
| 314 | `GET` | `/communication/sms` | Write SMS page | Admin | `admin.communication.sms.create` | `Admin\Communication\SmsComposerController@create` |
| 315 | `POST` | `/communication/sms` | Send an SMS | Admin | `admin.communication.sms.send` | `Admin\Communication\SmsComposerController@send` |
| 316 | `GET` | `/communication/softphone` | Softphone page | Admin | `admin.communication.softphone.index` | `Illuminate\Routing\ViewController` |
| 317 | `GET` | `/support` | Support ticket list | Admin | `admin.support.index` | `Admin\Communication\SupportTicketController@index` |
| 318 | `GET` | `/support/attachments/{attachment}` | Open a ticket attachment | Admin | `admin.support.attachment` | `Admin\Communication\SupportTicketController@attachment` |
| 319 | `GET` | `/support/{ticket}` | One ticket (marks it as read) | Admin | `admin.support.show` | `Admin\Communication\SupportTicketController@show` |
| 320 | `POST` | `/support/{ticket}/close` | Close a ticket | Admin | `admin.support.close` | `Admin\Communication\SupportTicketController@close` |
| 321 | `POST` | `/support/{ticket}/replies` | Reply to a ticket | Admin | `admin.support.reply` | `Admin\Communication\SupportTicketController@reply` |

## Admin: Live chat

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 322 | `GET` | `/live-chat` | Live chat page | Admin | `admin.chat.index` | `Admin\Chat\GroupController@index` |
| 323 | `POST` | `/live-chat` | Create a group | Admin | `admin.chat.store` | `Admin\Chat\GroupController@store` |
| 324 | `GET` | `/live-chat/batches` | Batches to add members from | Admin | `admin.chat.batches` | `Admin\Chat\MemberController@batches` |
| 325 | `GET` | `/live-chat/groups` | All groups, for the list | Admin | `admin.chat.groups` | `Admin\Chat\GroupController@list` |
| 326 | `POST` | `/live-chat/live-auth` | Sign in to many live channels at once | Admin | `admin.chat.live-auth` | `ChatSettingController@liveAuth` |
| 327 | `GET` | `/live-chat/settings` | My chat settings | Admin | `admin.chat.settings` | `ChatSettingController@show` |
| 328 | `PUT` | `/live-chat/settings` | Change my chat settings | Admin | `admin.chat.settings.update` | `ChatSettingController@update` |
| 329 | `GET` | `/live-chat/{group}` | Live chat page with this group open | Admin | `admin.chat.show` | `Admin\Chat\GroupController@index` |
| 330 | `POST` | `/live-chat/{group}` | Edit a group's name, description and picture | Admin | `admin.chat.update` | `Admin\Chat\GroupController@update` |
| 331 | `DELETE` | `/live-chat/{group}` | Delete a group | Admin | `admin.chat.destroy` | `Admin\Chat\GroupController@destroy` |
| 332 | `GET` | `/live-chat/{group}/browse` | Search messages or list media, files, links, voice, starred | Admin | `admin.chat.browse` | `Admin\Chat\MessageController@browse` |
| 333 | `GET` | `/live-chat/{group}/detail` | One group | Admin | `admin.chat.detail` | `Admin\Chat\GroupController@detail` |
| 334 | `POST` | `/live-chat/{group}/join` | Join a group | Admin | `admin.chat.join` | `Admin\Chat\MemberController@join` |
| 335 | `GET` | `/live-chat/{group}/members` | Members of a group | Admin | `admin.chat.members.index` | `Admin\Chat\MemberController@index` |
| 336 | `POST` | `/live-chat/{group}/members` | Add members | Admin | `admin.chat.members.store` | `Admin\Chat\MemberController@store` |
| 337 | `POST` | `/live-chat/{group}/members/batch` | Add every enrolled student of a batch | Admin | `admin.chat.members.batch` | `Admin\Chat\MemberController@batch` |
| 338 | `DELETE` | `/live-chat/{group}/members/{member}` | Remove a member (or leave) | Admin | `admin.chat.members.destroy` | `Admin\Chat\MemberController@destroy` |
| 339 | `PUT` | `/live-chat/{group}/members/{member}/role` | Make or dismiss a group admin | Admin | `admin.chat.members.role` | `Admin\Chat\MemberController@role` |
| 340 | `GET` | `/live-chat/{group}/mentions` | Members to mention with @ | Admin | `admin.chat.mentions` | `Admin\Chat\MemberController@mentions` |
| 341 | `GET` | `/live-chat/{group}/messages` | Messages of a group | Admin | `admin.chat.messages.index` | `Admin\Chat\MessageController@index` |
| 342 | `POST` | `/live-chat/{group}/messages` | Send a message or an uploaded file | Admin | `admin.chat.messages.store` | `Admin\Chat\MessageController@store` |
| 343 | `PATCH` | `/live-chat/{group}/messages/{message}` | Edit my message | Admin | `admin.chat.messages.update` | `Admin\Chat\MessageController@update` |
| 344 | `DELETE` | `/live-chat/{group}/messages/{message}` | Delete a message for me or for everyone | Admin | `admin.chat.messages.destroy` | `Admin\Chat\MessageController@destroy` |
| 345 | `GET` | `/live-chat/{group}/messages/{message}/file` | Open a message's file | Admin | `admin.chat.messages.file` | `Admin\Chat\MessageController@file` |
| 346 | `POST` | `/live-chat/{group}/messages/{message}/forward` | Forward a message to my other groups | Admin | `admin.chat.messages.forward` | `Admin\Chat\MessageController@forward` |
| 347 | `GET` | `/live-chat/{group}/messages/{message}/info` | Who has read my message, and when | Admin | `admin.chat.messages.info` | `Admin\Chat\MessageController@info` |
| 348 | `PUT` | `/live-chat/{group}/messages/{message}/pin` | Pin or unpin a message | Admin | `admin.chat.messages.pin` | `Admin\Chat\MessageController@pin` |
| 349 | `PUT` | `/live-chat/{group}/messages/{message}/reaction` | React to a message | Admin | `admin.chat.messages.react` | `Admin\Chat\MessageController@react` |
| 350 | `PUT` | `/live-chat/{group}/messages/{message}/star` | Star a message for me | Admin | `admin.chat.messages.star` | `Admin\Chat\MessageController@star` |
| 351 | `PUT` | `/live-chat/{group}/mine` | Mute a group or pin it in my list | Admin | `admin.chat.mine` | `Admin\Chat\GroupController@mine` |
| 352 | `GET` | `/live-chat/{group}/people` | Search people to add | Admin | `admin.chat.people` | `Admin\Chat\MemberController@search` |
| 353 | `PUT` | `/live-chat/{group}/permissions` | Change what members can do | Admin | `admin.chat.permissions` | `Admin\Chat\GroupController@permissions` |
| 354 | `POST` | `/live-chat/{group}/read` | Mark messages as read | Admin | `admin.chat.read` | `Admin\Chat\MessageController@read` |
| 355 | `POST` | `/live-chat/{group}/uploads` | Start a file upload, step 1 | Admin | `admin.chat.uploads.start` | `Admin\Chat\MessageController@startUploading` |
| 356 | `POST` | `/live-chat/{group}/uploads/{uploadId}/chunk` | Send one piece, step 2 | Admin | `admin.chat.uploads.chunk` | `Admin\Chat\MessageController@chunk` |
| 357 | `POST` | `/live-chat/{group}/uploads/{uploadId}/complete` | Finish the upload, step 3 | Admin | `admin.chat.uploads.complete` | `Admin\Chat\MessageController@complete` |
| 358 | `GET` | `/live-chat/{group}/uploads/{uploadId}/status` | Upload status | Admin | `admin.chat.uploads.status` | `Admin\Chat\MessageController@status` |

## Admin: Website

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 359 | `GET` | `/website/hero` | Hero slide list | Admin | `admin.website.hero.index` | `Admin\Website\HeroContentController@index` |
| 360 | `POST` | `/website/hero` | Add a hero slide | Admin | `admin.website.hero.store` | `Admin\Website\HeroContentController@store` |
| 361 | `GET` | `/website/hero-settings` | Hero settings page | Admin | `admin.website.hero-settings.edit` | `Admin\Website\HeroSettingController@edit` |
| 362 | `PUT` | `/website/hero-settings` | Save hero settings | Admin | `admin.website.hero-settings.update` | `Admin\Website\HeroSettingController@update` |
| 363 | `PUT` | `/website/hero/{hero}` | Save a hero slide | Admin | `admin.website.hero.update` | `Admin\Website\HeroContentController@update` |
| 364 | `DELETE` | `/website/hero/{hero}` | Delete a hero slide | Admin | `admin.website.hero.destroy` | `Admin\Website\HeroContentController@destroy` |
| 365 | `PATCH` | `/website/hero/{hero}/toggle` | Show or hide a hero slide | Admin | `admin.website.hero.toggle` | `Admin\Website\HeroContentController@toggle` |
| 366 | `GET` | `/website/popups` | Popup list | Admin | `admin.website.popups.index` | `Admin\Website\PopupController@index` |
| 367 | `POST` | `/website/popups` | Add a popup | Admin | `admin.website.popups.store` | `Admin\Website\PopupController@store` |
| 368 | `PUT` | `/website/popups/{popup}` | Save a popup | Admin | `admin.website.popups.update` | `Admin\Website\PopupController@update` |
| 369 | `DELETE` | `/website/popups/{popup}` | Delete a popup | Admin | `admin.website.popups.destroy` | `Admin\Website\PopupController@destroy` |
| 370 | `PATCH` | `/website/popups/{popup}/toggle` | Turn a popup on or off | Admin | `admin.website.popups.toggle` | `Admin\Website\PopupController@toggle` |

## Admin: Security

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 371 | `GET` | `/security/device-limits` | Device limits page | Admin | `admin.device-limits.index` | `Admin\Security\DeviceLimitController@index` |
| 372 | `PUT` | `/security/device-limits/{type}` | Save the device limit for a user type | Admin | `admin.device-limits.update` | `Admin\Security\DeviceLimitController@update` |
| 373 | `GET` | `/security/login-info` | Login history | Admin | `admin.login-infos.index` | `Admin\Security\LoginInfoController@index` |
| 374 | `GET` | `/security/login-info/{loginInfo}/location` | Location of a login's IP (JSON) | Admin | `admin.login-infos.location` | `Admin\Security\LoginInfoController@location` |

## Admin: System

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 375 | `GET` | `/system/file-types` | Allowed file types | Admin | `admin.file-types.index` | `Admin\System\FileTypeController@index` |
| 376 | `POST` | `/system/file-types` | Add a file type | Admin | `admin.file-types.store` | `Admin\System\FileTypeController@store` |
| 377 | `PUT PATCH` | `/system/file-types/{fileType}` | Save a file type | Admin | `admin.file-types.update` | `Admin\System\FileTypeController@update` |
| 378 | `DELETE` | `/system/file-types/{fileType}` | Delete a file type | Admin | `admin.file-types.destroy` | `Admin\System\FileTypeController@destroy` |
| 379 | `GET` | `/system/google-meet` | Google Meet settings page | Admin | `admin.google-meet.index` | `Admin\System\GoogleMeetController@index` |
| 380 | `DELETE` | `/system/google-meet` | Disconnect the Google account | Admin | `admin.google-meet.disconnect` | `Admin\System\GoogleMeetController@disconnect` |
| 381 | `GET` | `/system/google-meet/callback` | Google returns here after sign-in | Admin | `admin.google-meet.callback` | `Admin\System\GoogleMeetController@callback` |
| 382 | `PUT` | `/system/google-meet/client` | Save the Google client ID and secret | Admin | `admin.google-meet.client` | `Admin\System\GoogleMeetController@saveClient` |
| 383 | `GET` | `/system/google-meet/connect` | Go to Google's sign-in page | Admin | `admin.google-meet.connect` | `Admin\System\GoogleMeetController@connect` |
| 384 | `POST` | `/system/google-meet/link` | Create a new Google Meet link (JSON) | Admin | `admin.google-meet.link` | `Admin\System\GoogleMeetController@link` |
| 385 | `GET` | `/system/logs` | Logs page | Admin | `admin.logs.index` | `Admin\System\LogController@index` |
| 386 | `GET` | `/system/meta-pixel` | Meta Pixel settings page | Admin | `admin.meta-pixel.edit` | `Admin\System\MetaPixelController@edit` |
| 387 | `PUT` | `/system/meta-pixel` | Save Meta Pixel settings | Admin | `admin.meta-pixel.update` | `Admin\System\MetaPixelController@update` |
| 388 | `GET` | `/system/security-check` | Security check page | Admin | `admin.security-check.index` | `Admin\System\SecurityCheckController@index` |
| 389 | `POST` | `/system/security-check/check/{check}` | Run one security check | Admin | `admin.security-check.check` | `Admin\System\SecurityCheckController@check` |
| 390 | `POST` | `/system/security-check/files` | Scan the next group of files | Admin | `admin.security-check.files` | `Admin\System\SecurityCheckController@files` |
| 391 | `DELETE` | `/system/security-check/quarantine/{quarantine}` | Delete a quarantined file for good | Admin | `admin.security-check.destroy` | `Admin\System\SecurityCheckController@destroy` |
| 392 | `POST` | `/system/security-check/quarantine/{quarantine}/restore` | Put a quarantined file back | Admin | `admin.security-check.restore` | `Admin\System\SecurityCheckController@restore` |
| 393 | `POST` | `/system/security-check/start` | Start a file scan | Admin | `admin.security-check.start` | `Admin\System\SecurityCheckController@start` |
| 394 | `GET` | `/system/server` | Server information page | Admin | `admin.server.index` | `Admin\System\ServerController@index` |
| 395 | `GET` | `/system/sms` | SMS settings page | Admin | `admin.sms-settings.edit` | `Admin\System\SmsSettingController@edit` |
| 396 | `PUT` | `/system/sms` | Save SMS settings | Admin | `admin.sms-settings.update` | `Admin\System\SmsSettingController@update` |
| 397 | `GET` | `/system/sms/balance` | SMS balance (JSON) | Admin | `admin.sms-settings.balance` | `Admin\System\SmsSettingController@balance` |

## File upload

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 398 | `POST` | `/chunkit/initiate` | Start an upload | Admin | `chunkit.initiate` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@initiate` |
| 399 | `POST` | `/chunkit/{uploadId}/chunk` | Send one part of the file | Admin | `chunkit.chunk` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@chunk` |
| 400 | `POST` | `/chunkit/{uploadId}/complete` | Finish and join the parts | Admin | `chunkit.complete` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@complete` |
| 401 | `GET` | `/chunkit/{uploadId}/status` | Upload progress, to continue after a break | Admin | `chunkit.status` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@status` |

## Invoices

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 402 | `GET` | `/invoice/{token}` | Invoice page | No | `invoice.show` | `InvoiceController@show` |
| 403 | `GET` | `/invoice/{token}/download` | Download the invoice PDF | No | `invoice.download` | `InvoiceController@download` |

## Media links

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 404 | `GET` | `/media/assignment/{assignment}/{enrollment}` | Open an assignment file | Signed link | `student.media.assignment` | `StudentMediaController@assignment` |
| 405 | `GET` | `/media/chat/{message}/{member}` | Open a file of a chat message | Signed link | `chat.file` | `ChatFileController` |
| 406 | `GET` | `/media/content/{content}` | Free preview video | Signed link | `content.preview` | `ContentFileController` |
| 407 | `GET` | `/media/exam-paper/{exam}/{enrollment}` | Open the exam paper, once the exam has started | Signed link | `student.media.exam-paper` | `StudentMediaController@examPaper` |
| 408 | `GET` | `/media/resource/{resource}/{enrollment}` | Open a course resource | Signed link | `student.media.resource` | `StudentMediaController@resource` |
| 409 | `GET` | `/media/stream/{content}/{enrollment}` | Play an enrolled student's video | Signed link | `student.media.content` | `StudentMediaController@content` |
| 410 | `GET` | `/media/submission/{result}` | Open the student's own submitted file | Signed link | `student.media.submission` | `StudentMediaController@submission` |

## Framework

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 411 | `GET POST` | `/broadcasting/auth` | Check access to a live channel (Reverb) | Session | - | `Illuminate\Broadcasting\BroadcastController@authenticate` |
| 412 | `GET` | `/sanctum/csrf-cookie` | Set the CSRF cookie (Sanctum) | No | `sanctum.csrf-cookie` | `Laravel\Sanctum\Http\Controllers\CsrfCookieController@show` |
| 413 | `GET` | `/storage/{path}` | Open a local storage file by signed link | Signed link | `storage.local` | `Closure` |
| 414 | `PUT` | `/storage/{path}` | Upload a local storage file by signed link | Signed link | `storage.local.upload` | `Closure` |
| 415 | `GET` | `/up` | Health check | No | - | `Closure` |
