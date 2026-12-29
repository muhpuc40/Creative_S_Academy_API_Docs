# All routes

All 344 routes of the Creative S Academy backend, the same number as `php artisan route:list`.

- **Local address:** `http://127.0.0.1:8000`, then the path.
- **Login column:** `Token` = send `Authorization: Bearer {token}`. `Admin` = logged-in, active admin. `Signed link` = works only with a link the system creates. `Session` = refused unless a user is logged in. `No` = open to everyone.
- **GET routes** also answer `HEAD`.
- **Invoices:** the path is `/invoice/{token}` when `INVOICE_DOMAIN` in `.env` is empty. With a domain it is `https://{domain}/{token}`.

## Contents

| Section | Routes |
|---|---|
| [API: Public](#api-public) | 12 |
| [API: Shared by several user types](#api-shared-by-several-user-types) | 28 |
| [API: Student](#api-student) | 36 |
| [API: Affiliate](#api-affiliate) | 5 |
| [API: Instructor](#api-instructor) | 22 |
| [Admin: Login and account](#admin-login-and-account) | 16 |
| [Admin: People](#admin-people) | 42 |
| [Admin: Courses](#admin-courses) | 42 |
| [Admin: Batches](#admin-batches) | 40 |
| [Admin: Sales](#admin-sales) | 28 |
| [Admin: Payouts](#admin-payouts) | 6 |
| [Admin: Communication and support](#admin-communication-and-support) | 11 |
| [Admin: Website](#admin-website) | 12 |
| [Admin: Security](#admin-security) | 4 |
| [Admin: System](#admin-system) | 23 |
| [File upload](#file-upload) | 4 |
| [Invoices](#invoices) | 2 |
| [Media links](#media-links) | 6 |
| [Framework](#framework) | 5 |
| **Total** | **344** |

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

## API: Student

### Student: Exams and assignments

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 41 | `GET` | `/api/v1/{type}/assignments/{assignmentId}` | One assignment | Student | Token | - | `Api\SubmissionController@assignment` |
| 42 | `POST` | `/api/v1/{type}/assignments/{assignmentId}/submission` | Submit an assignment | Student | Token | - | `Api\SubmissionController@submitAssignment` |
| 43 | `GET` | `/api/v1/{type}/exams/{examId}` | One exam | Student | Token | - | `Api\SubmissionController@exam` |
| 44 | `POST` | `/api/v1/{type}/exams/{examId}/answer` | Send an exam answer | Student | Token | - | `Api\SubmissionController@submitExam` |

### Student: Courses

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 45 | `GET` | `/api/v1/{type}/certificates` | My certificates | Student | Token | - | `Api\StudentCertificateController@index` |
| 46 | `GET` | `/api/v1/{type}/dashboard` | Dashboard | Student | Token | - | `Api\DashboardController@index` |
| 47 | `GET` | `/api/v1/{type}/enrollments` | My courses | Student | Token | - | `Api\EnrollmentController@index` |
| 48 | `POST` | `/api/v1/{type}/enrollments/{enrollmentId}/renew` | Renew access | Student | Token | - | `Api\EnrollmentController@renew` |

### Student: Checkout and payments

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 49 | `POST` | `/api/v1/{type}/checkout/order` | Create the order | Student | Token | - | `Api\CheckoutController@store` |
| 50 | `POST` | `/api/v1/{type}/checkout/quote` | Price preview | Student | Token | - | `Api\CheckoutController@quote` |
| 51 | `GET` | `/api/v1/{type}/orders` | My orders | Student | Token | - | `Api\OrderController@index` |
| 52 | `GET` | `/api/v1/{type}/orders/{orderNo}` | One order | Student | Token | - | `Api\OrderController@show` |
| 53 | `POST` | `/api/v1/{type}/payments` | Submit a payment | Student | Token | - | `Api\PaymentController@store` |
| 54 | `GET` | `/api/v1/{type}/payments` | My payments | Student | Token | - | `Api\PaymentController@index` |

### Student: Videos, resources and classes

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 55 | `POST` | `/api/v1/{type}/classes/{classId}/join` | Join a live class | Student | Token | - | `Api\ClassController@join` |
| 56 | `GET` | `/api/v1/{type}/classes/{classId}/recording` | Play a class recording | Student | Token | - | `Api\ClassController@recording` |
| 57 | `POST` | `/api/v1/{type}/classes/{classId}/recording/complete` | Mark a recording as complete | Student | Token | - | `Api\ClassController@completeRecording` |
| 58 | `POST` | `/api/v1/{type}/classes/{classId}/recording/position` | Save the recording position | Student | Token | - | `Api\ClassController@recordingPosition` |
| 59 | `POST` | `/api/v1/{type}/items/{itemId}/complete` | Mark a video as complete | Student | Token | - | `Api\LearningController@complete` |
| 60 | `GET` | `/api/v1/{type}/items/{itemId}/play` | Play a recorded video | Student | Token | - | `Api\LearningController@play` |
| 61 | `POST` | `/api/v1/{type}/items/{itemId}/position` | Save the video position | Student | Token | - | `Api\LearningController@position` |
| 62 | `GET` | `/api/v1/{type}/items/{itemId}/resource` | Open a resource | Student | Token | - | `Api\LearningController@resource` |

### Student: Course pages

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 63 | `GET` | `/api/v1/{type}/learn/{courseSlug}` | Course home | Student | Token | - | `Api\LearnController@overview` |
| 64 | `GET` | `/api/v1/{type}/learn/{courseSlug}/attendance` | My attendance | Student | Token | - | `Api\LearnController@attendance` |
| 65 | `GET` | `/api/v1/{type}/learn/{courseSlug}/modules/{moduleId}` | One module with its items | Student | Token | - | `Api\LearnController@module` |
| 66 | `GET` | `/api/v1/{type}/learn/{courseSlug}/outline` | Stages, modules and items | Student | Token | - | `Api\LearnController@outline` |
| 67 | `GET` | `/api/v1/{type}/learn/{courseSlug}/resources` | Resources | Student | Token | - | `Api\LearnController@resources` |
| 68 | `GET` | `/api/v1/{type}/learn/{courseSlug}/results` | My results | Student | Token | - | `Api\LearnController@results` |
| 69 | `GET` | `/api/v1/{type}/learn/{courseSlug}/schedule` | Schedule | Student | Token | - | `Api\LearnController@schedule` |

### Student: Browser notifications

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 70 | `GET` | `/api/v1/{type}/push` | The key to subscribe with | Student | Token | - | `Api\PushSubscriptionController@show` |
| 71 | `POST` | `/api/v1/{type}/push/subscribe` | Turn on for this browser | Student | Token | - | `Api\PushSubscriptionController@subscribe` |
| 72 | `POST` | `/api/v1/{type}/push/unsubscribe` | Turn off for this browser | Student | Token | - | `Api\PushSubscriptionController@unsubscribe` |

### Student: File upload

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 73 | `POST` | `/api/v1/{type}/uploads` | Start an upload, step 1 | Student | Token | - | `Api\StudentUploadController@initiate` |
| 74 | `POST` | `/api/v1/{type}/uploads/{uploadId}/chunk` | Send one piece, step 2 | Student | Token | - | `Api\StudentUploadController@chunk` |
| 75 | `POST` | `/api/v1/{type}/uploads/{uploadId}/complete` | Finish the upload, step 3 | Student | Token | - | `Api\StudentUploadController@complete` |
| 76 | `GET` | `/api/v1/{type}/uploads/{uploadId}/status` | Upload status | Student | Token | - | `Api\StudentUploadController@status` |

## API: Affiliate

### Affiliate: Referrals and earnings

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 77 | `GET` | `/api/v1/{type}/commission-rate` | Commission rules | Affiliate | Token | - | `Api\Affiliate\CommissionRateController@show` |
| 78 | `GET` | `/api/v1/{type}/earnings` | Commissions | Affiliate | Token | - | `Api\Affiliate\EarningController@index` |
| 79 | `GET` | `/api/v1/{type}/earnings/{commission}` | One commission | Affiliate | Token | - | `Api\Affiliate\EarningController@show` |
| 80 | `GET` | `/api/v1/{type}/referrals` | Clicks and sign-ups | Affiliate | Token | - | `Api\Affiliate\ReferralController@index` |
| 81 | `GET` | `/api/v1/{type}/share` | Courses and combos to share | Affiliate | Token | - | `Api\Affiliate\ShareController@show` |

## API: Instructor

### Instructor: Grading

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 82 | `GET` | `/api/v1/{type}/assignments/{assignment}` | Assignment and its submissions | Instructor | Token | - | `Api\Instructor\GradingController@assignment` |
| 83 | `GET` | `/api/v1/{type}/assignments/{assignment}/file` | Open the assignment file | Instructor | Token | - | `Api\Instructor\GradingController@brief` |
| 84 | `GET` | `/api/v1/{type}/exams/{exam}` | Exam and its answers | Instructor | Token | - | `Api\Instructor\GradingController@exam` |
| 85 | `POST` | `/api/v1/{type}/exams/{exam}/absent-all` | Mark everyone without an answer absent | Instructor | Token | - | `Api\Instructor\GradingController@absentAll` |
| 86 | `POST` | `/api/v1/{type}/exams/{exam}/absent/{enrollment}` | Mark one student absent | Instructor | Token | - | `Api\Instructor\GradingController@absent` |
| 87 | `GET` | `/api/v1/{type}/exams/{exam}/paper` | Open the exam paper | Instructor | Token | - | `Api\Instructor\GradingController@paper` |
| 88 | `DELETE` | `/api/v1/{type}/results/{result}/absent` | Undo an absent mark | Instructor | Token | - | `Api\Instructor\GradingController@undoAbsent` |
| 89 | `GET` | `/api/v1/{type}/results/{result}/file` | Open a student's file | Instructor | Token | - | `Api\Instructor\GradingController@file` |
| 90 | `PATCH` | `/api/v1/{type}/results/{result}/grade` | Give marks and feedback | Instructor | Token | - | `Api\Instructor\GradingController@grade` |

### Instructor: Earnings

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 91 | `GET` | `/api/v1/{type}/batch-earnings` | My earnings | Instructor | Token | - | `Api\Instructor\EarningController@index` |

### Instructor: Dashboard and batches

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 92 | `GET` | `/api/v1/{type}/batches` | My batches | Instructor | Token | - | `Api\Instructor\BatchController@index` |
| 93 | `GET` | `/api/v1/{type}/batches/{code}` | Batch overview | Instructor | Token | - | `Api\Instructor\BatchController@show` |
| 94 | `GET` | `/api/v1/{type}/batches/{code}/assignments` | Assignments they grade | Instructor | Token | - | `Api\Instructor\BatchController@assignments` |
| 95 | `GET` | `/api/v1/{type}/batches/{code}/classes` | Class schedule | Instructor | Token | - | `Api\Instructor\BatchController@classes` |
| 96 | `GET` | `/api/v1/{type}/batches/{code}/exams` | Exams they grade | Instructor | Token | - | `Api\Instructor\BatchController@exams` |
| 97 | `GET` | `/api/v1/{type}/batches/{code}/fund` | Instructor fund | Instructor | Token | - | `Api\Instructor\BatchController@fund` |
| 98 | `GET` | `/api/v1/{type}/batches/{code}/fund/payments` | Payments into the fund | Instructor | Token | - | `Api\Instructor\BatchController@fundPayments` |
| 99 | `GET` | `/api/v1/{type}/batches/{code}/students` | Students | Instructor | Token | - | `Api\Instructor\BatchController@students` |
| 100 | `GET` | `/api/v1/{type}/home` | Dashboard | Instructor | Token | - | `Api\Instructor\HomeController@show` |

### Instructor: Classes and attendance

| # | Method | Path | What it does | Users | Login | Route name | Controller |
|---|---|---|---|---|---|---|---|
| 101 | `GET` | `/api/v1/{type}/classes/{class}/attendance` | Attendance of a class | Instructor | Token | - | `Api\Instructor\AttendanceController@show` |
| 102 | `PUT` | `/api/v1/{type}/classes/{class}/attendance/{enrollment}` | Mark one student | Instructor | Token | - | `Api\Instructor\AttendanceController@mark` |
| 103 | `GET` | `/api/v1/{type}/classes/{class}/join` | Start class | Instructor | Token | - | `Api\Instructor\ClassController@join` |

# Part 2: Web routes

The admin panel (Blade pages) and the links Laravel opens directly.

## Admin: Login and account

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 104 | `ANY` | `/` | Redirects to the dashboard | Admin | - | `Illuminate\Routing\RedirectController` |
| 105 | `GET` | `/login` | Login page | No | `admin.login` | `Admin\Auth\LoginController@show` |
| 106 | `POST` | `/login` | Check login and password, step 1 | No | - | `Admin\Auth\LoginController@store` |
| 107 | `POST` | `/login/cancel` | Cancel the login and start again | No | `admin.login.cancel` | `Admin\Auth\LoginController@cancel` |
| 108 | `GET` | `/login/devices` | Choose which old device to sign out when the device limit is reached | No | `admin.login.devices` | `Admin\Auth\LoginController@devices` |
| 109 | `POST` | `/login/devices` | Sign out the chosen device and continue | No | `admin.login.devices.choose` | `Admin\Auth\LoginController@chooseDevice` |
| 110 | `POST` | `/login/send-code` | Send the login code, step 2 | No | `admin.login.send-code` | `Admin\Auth\LoginController@sendCode` |
| 111 | `GET` | `/login/verify` | Page to enter the login code | No | `admin.login.verify` | `Admin\Auth\LoginController@verifyPage` |
| 112 | `POST` | `/login/verify` | Check the login code, step 3 | No | `admin.login.verify.submit` | `Admin\Auth\LoginController@verify` |
| 113 | `POST` | `/logout` | Log out | Admin | `admin.logout` | `Admin\Auth\LoginController@destroy` |
| 114 | `GET` | `/account/devices` | The admin's own devices | Admin | `admin.account.devices` | `Admin\AccountController@devices` |
| 115 | `POST` | `/account/devices/revoke` | Sign out another device (current password needed) | Admin | `admin.account.devices.revoke` | `Admin\AccountController@revokeDevice` |
| 116 | `PUT` | `/account/password` | Change own password | Admin | `admin.account.password` | `Admin\AccountController@updatePassword` |
| 117 | `GET` | `/account/profile` | Own profile page | Admin | `admin.account.profile` | `Admin\AccountController@profile` |
| 118 | `PUT` | `/account/profile` | Save own profile | Admin | `admin.account.profile.update` | `Admin\AccountController@updateProfile` |
| 119 | `GET` | `/dashboard` | Dashboard | Admin | `admin.dashboard` | `Admin\DashboardController@index` |

## Admin: People

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 120 | `GET` | `/people/affiliates` | Affiliate list | Admin | `admin.affiliates.index` | `Admin\People\Affiliate\AffiliateController@index` |
| 121 | `POST` | `/people/affiliates` | Create an affiliate | Admin | `admin.affiliates.store` | `Admin\People\Affiliate\AffiliateController@store` |
| 122 | `GET` | `/people/affiliates/create` | New affiliate form | Admin | `admin.affiliates.create` | `Admin\People\Affiliate\AffiliateController@create` |
| 123 | `GET` | `/people/affiliates/{affiliate}` | One affiliate's page | Admin | `admin.affiliates.show` | `Admin\People\Affiliate\AffiliateController@show` |
| 124 | `POST` | `/people/affiliates/{affiliate}/account/force-logout` | Sign out of all devices; the next login needs a code | Admin | `admin.affiliates.account.force-logout` | `Admin\People\Affiliate\AffiliateActionController@forceLogout` |
| 125 | `POST` | `/people/affiliates/{affiliate}/account/logout` | Sign the affiliate out of all devices | Admin | `admin.affiliates.account.logout` | `Admin\People\Affiliate\AffiliateActionController@logout` |
| 126 | `PUT` | `/people/affiliates/{affiliate}/account/password` | Set a new password and sign out everywhere | Admin | `admin.affiliates.account.password` | `Admin\People\Affiliate\AffiliateActionController@password` |
| 127 | `PATCH` | `/people/affiliates/{affiliate}/account/reactivate` | Let the affiliate sign in again | Admin | `admin.affiliates.account.reactivate` | `Admin\People\Affiliate\AffiliateActionController@reactivate` |
| 128 | `PATCH` | `/people/affiliates/{affiliate}/account/suspend` | Suspend the account and sign it out everywhere | Admin | `admin.affiliates.account.suspend` | `Admin\People\Affiliate\AffiliateActionController@suspend` |
| 129 | `PATCH` | `/people/affiliates/{affiliate}/approve` | Approve a pending affiliate | Admin | `admin.affiliates.approve` | `Admin\People\Affiliate\AffiliateController@approve` |
| 130 | `PATCH` | `/people/affiliates/{affiliate}/details/{section}` | Save one section of the profile details | Admin | `admin.affiliates.details` | `Admin\People\Affiliate\AffiliateDetailsController@update` |
| 131 | `GET` | `/people/affiliates/{affiliate}/id-document` | Open the ID document | Admin | `admin.affiliates.document` | `Admin\People\Affiliate\AffiliateController@document` |
| 132 | `PATCH` | `/people/affiliates/{affiliate}/reactivate` | Reactivate a suspended affiliate | Admin | `admin.affiliates.reactivate` | `Admin\People\Affiliate\AffiliateController@reactivate` |
| 133 | `PATCH` | `/people/affiliates/{affiliate}/reject` | Reject a pending affiliate | Admin | `admin.affiliates.reject` | `Admin\People\Affiliate\AffiliateController@reject` |
| 134 | `PATCH` | `/people/affiliates/{affiliate}/suspend` | Suspend an approved affiliate | Admin | `admin.affiliates.suspend` | `Admin\People\Affiliate\AffiliateController@suspend` |
| 135 | `GET` | `/people/instructors` | Instructor list | Admin | `admin.instructors.index` | `Admin\People\Instructor\InstructorController@index` |
| 136 | `POST` | `/people/instructors` | Create an instructor | Admin | `admin.instructors.store` | `Admin\People\Instructor\InstructorController@store` |
| 137 | `GET` | `/people/instructors/create` | New instructor form | Admin | `admin.instructors.create` | `Admin\People\Instructor\InstructorController@create` |
| 138 | `GET` | `/people/instructors/{instructor}` | One instructor's page | Admin | `admin.instructors.show` | `Admin\People\Instructor\InstructorController@show` |
| 139 | `POST` | `/people/instructors/{instructor}/account/force-logout` | Sign out of all devices; the next login needs a code | Admin | `admin.instructors.account.force-logout` | `Admin\People\Instructor\InstructorActionController@forceLogout` |
| 140 | `POST` | `/people/instructors/{instructor}/account/logout` | Sign the instructor out of all devices | Admin | `admin.instructors.account.logout` | `Admin\People\Instructor\InstructorActionController@logout` |
| 141 | `PUT` | `/people/instructors/{instructor}/account/password` | Set a new password and sign out everywhere | Admin | `admin.instructors.account.password` | `Admin\People\Instructor\InstructorActionController@password` |
| 142 | `PATCH` | `/people/instructors/{instructor}/account/reactivate` | Let the instructor sign in again | Admin | `admin.instructors.account.reactivate` | `Admin\People\Instructor\InstructorActionController@reactivate` |
| 143 | `PATCH` | `/people/instructors/{instructor}/account/suspend` | Suspend the account and sign it out everywhere | Admin | `admin.instructors.account.suspend` | `Admin\People\Instructor\InstructorActionController@suspend` |
| 144 | `PATCH` | `/people/instructors/{instructor}/approve` | Approve a pending instructor | Admin | `admin.instructors.approve` | `Admin\People\Instructor\InstructorController@approve` |
| 145 | `GET` | `/people/instructors/{instructor}/batches/{batch}` | One of the instructor's batches: their classes and money | Admin | `admin.instructors.batch` | `Admin\People\Instructor\InstructorController@batch` |
| 146 | `PATCH` | `/people/instructors/{instructor}/details/{section}` | Save one section of the profile details | Admin | `admin.instructors.details` | `Admin\People\Instructor\InstructorDetailsController@update` |
| 147 | `GET` | `/people/instructors/{instructor}/id-document` | Open the ID document | Admin | `admin.instructors.document` | `Admin\People\Instructor\InstructorController@document` |
| 148 | `PATCH` | `/people/instructors/{instructor}/reactivate` | Reactivate a suspended instructor | Admin | `admin.instructors.reactivate` | `Admin\People\Instructor\InstructorController@reactivate` |
| 149 | `PATCH` | `/people/instructors/{instructor}/reject` | Reject a pending instructor | Admin | `admin.instructors.reject` | `Admin\People\Instructor\InstructorController@reject` |
| 150 | `PATCH` | `/people/instructors/{instructor}/suspend` | Suspend an approved instructor | Admin | `admin.instructors.suspend` | `Admin\People\Instructor\InstructorController@suspend` |
| 151 | `GET` | `/people/students` | Student list | Admin | `admin.students.index` | `Admin\People\Student\StudentController@index` |
| 152 | `POST` | `/people/students` | Create a student | Admin | `admin.students.store` | `Admin\People\Student\StudentController@store` |
| 153 | `GET` | `/people/students/create` | New student form | Admin | `admin.students.create` | `Admin\People\Student\StudentController@create` |
| 154 | `GET` | `/people/students/search` | Search active students (JSON) | Admin | `admin.students.search` | `Admin\People\Student\StudentController@search` |
| 155 | `GET` | `/people/students/{student}` | One student's page | Admin | `admin.students.show` | `Admin\People\Student\StudentController@show` |
| 156 | `PUT` | `/people/students/{student}` | Save the student's profile | Admin | `admin.students.update` | `Admin\People\Student\StudentController@update` |
| 157 | `POST` | `/people/students/{student}/force-logout` | Sign out of all devices; the next login needs a code | Admin | `admin.students.force-logout` | `Admin\People\Student\StudentActionController@forceLogout` |
| 158 | `POST` | `/people/students/{student}/logout` | Sign the student out of all devices | Admin | `admin.students.logout` | `Admin\People\Student\StudentActionController@logout` |
| 159 | `PUT` | `/people/students/{student}/password` | Set a new password and sign out everywhere | Admin | `admin.students.password` | `Admin\People\Student\StudentActionController@password` |
| 160 | `PATCH` | `/people/students/{student}/reactivate` | Let the student sign in again | Admin | `admin.students.reactivate` | `Admin\People\Student\StudentActionController@reactivate` |
| 161 | `PATCH` | `/people/students/{student}/suspend` | Suspend the account and sign it out everywhere | Admin | `admin.students.suspend` | `Admin\People\Student\StudentActionController@suspend` |

## Admin: Courses

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 162 | `GET` | `/courses` | Course list | Admin | `admin.courses.index` | `Admin\Course\CourseController@index` |
| 163 | `POST` | `/courses` | Create a course | Admin | `admin.courses.store` | `Admin\Course\CourseController@store` |
| 164 | `GET` | `/courses/create` | New course form | Admin | `admin.courses.create` | `Admin\Course\CourseController@create` |
| 165 | `GET` | `/courses/upload-content` | Video and content library | Admin | `admin.library.content.index` | `Admin\Course\CourseContentController@index` |
| 166 | `POST` | `/courses/upload-content` | Add content to the library | Admin | `admin.library.content.store` | `Admin\Course\CourseContentController@store` |
| 167 | `PUT` | `/courses/upload-content/{content}` | Save content details | Admin | `admin.library.content.update` | `Admin\Course\CourseContentController@update` |
| 168 | `DELETE` | `/courses/upload-content/{content}` | Delete content | Admin | `admin.library.content.destroy` | `Admin\Course\CourseContentController@destroy` |
| 169 | `GET` | `/courses/upload-content/{content}/file` | Open the content file | Admin | `admin.library.content.file` | `ContentFileController` |
| 170 | `GET` | `/courses/upload-resource` | Resource library | Admin | `admin.library.resources.index` | `Admin\Course\CourseResourceController@index` |
| 171 | `POST` | `/courses/upload-resource` | Add a resource | Admin | `admin.library.resources.store` | `Admin\Course\CourseResourceController@store` |
| 172 | `PUT` | `/courses/upload-resource/{resource}` | Save a resource | Admin | `admin.library.resources.update` | `Admin\Course\CourseResourceController@update` |
| 173 | `DELETE` | `/courses/upload-resource/{resource}` | Delete a resource | Admin | `admin.library.resources.destroy` | `Admin\Course\CourseResourceController@destroy` |
| 174 | `GET` | `/courses/upload-resource/{resource}/file` | Open the resource file | Admin | `admin.library.resources.file` | `Admin\Course\CourseResourceController@file` |
| 175 | `GET` | `/courses/{course}` | One course with everything in it | Admin | `admin.courses.show` | `Admin\Course\CourseController@show` |
| 176 | `PUT` | `/courses/{course}` | Save a course | Admin | `admin.courses.update` | `Admin\Course\CourseController@update` |
| 177 | `DELETE` | `/courses/{course}` | Delete a course (soft delete; buyers keep their data) | Admin | `admin.courses.destroy` | `Admin\Course\CourseController@destroy` |
| 178 | `POST` | `/courses/{course}/curricula` | Add a curriculum stage to a course | Admin | `admin.curricula.store` | `Admin\Course\CourseCurriculumController@store` |
| 179 | `GET` | `/courses/{course}/edit` | Edit course form | Admin | `admin.courses.edit` | `Admin\Course\CourseController@edit` |
| 180 | `POST` | `/courses/{course}/faqs` | Add a FAQ to a course | Admin | `admin.faqs.store` | `Admin\Course\CourseFaqController@store` |
| 181 | `POST` | `/courses/{course}/outcomes` | Add a learning outcome to a course | Admin | `admin.outcomes.store` | `Admin\Course\CourseLearningOutcomeController@store` |
| 182 | `POST` | `/courses/{course}/prices` | Add a price to a course | Admin | `admin.prices.store` | `Admin\Course\CoursePriceController@store` |
| 183 | `GET` | `/course-categories` | Category list | Admin | `admin.categories.index` | `Admin\Course\CourseCategoryController@index` |
| 184 | `POST` | `/course-categories` | Create a category | Admin | `admin.categories.store` | `Admin\Course\CourseCategoryController@store` |
| 185 | `PUT` | `/course-categories/{category}` | Save a category | Admin | `admin.categories.update` | `Admin\Course\CourseCategoryController@update` |
| 186 | `DELETE` | `/course-categories/{category}` | Delete a category | Admin | `admin.categories.destroy` | `Admin\Course\CourseCategoryController@destroy` |
| 187 | `PUT` | `/curricula/{curriculum}` | Save a curriculum stage | Admin | `admin.curricula.update` | `Admin\Course\CourseCurriculumController@update` |
| 188 | `DELETE` | `/curricula/{curriculum}` | Delete a curriculum stage | Admin | `admin.curricula.destroy` | `Admin\Course\CourseCurriculumController@destroy` |
| 189 | `POST` | `/curricula/{curriculum}/modules` | Add a module to a curriculum stage | Admin | `admin.modules.store` | `Admin\Course\CourseModuleController@store` |
| 190 | `PUT` | `/modules/{module}` | Save a module | Admin | `admin.modules.update` | `Admin\Course\CourseModuleController@update` |
| 191 | `DELETE` | `/modules/{module}` | Delete a module | Admin | `admin.modules.destroy` | `Admin\Course\CourseModuleController@destroy` |
| 192 | `POST` | `/modules/{module}/items` | Add an item to a module | Admin | `admin.items.store` | `Admin\Course\CourseModuleItemController@store` |
| 193 | `PUT` | `/items/{item}` | Save a module item | Admin | `admin.items.update` | `Admin\Course\CourseModuleItemController@update` |
| 194 | `DELETE` | `/items/{item}` | Delete a module item | Admin | `admin.items.destroy` | `Admin\Course\CourseModuleItemController@destroy` |
| 195 | `POST` | `/prices/{price}/rules` | Add a payment rule to a price | Admin | `admin.rules.store` | `Admin\Course\CoursePaymentRuleController@store` |
| 196 | `PUT` | `/rules/{rule}` | Save a payment rule | Admin | `admin.rules.update` | `Admin\Course\CoursePaymentRuleController@update` |
| 197 | `DELETE` | `/rules/{rule}` | Delete a payment rule | Admin | `admin.rules.destroy` | `Admin\Course\CoursePaymentRuleController@destroy` |
| 198 | `PUT` | `/faqs/{faq}` | Save a FAQ | Admin | `admin.faqs.update` | `Admin\Course\CourseFaqController@update` |
| 199 | `DELETE` | `/faqs/{faq}` | Delete a FAQ | Admin | `admin.faqs.destroy` | `Admin\Course\CourseFaqController@destroy` |
| 200 | `PUT` | `/outcomes/{outcome}` | Save a learning outcome | Admin | `admin.outcomes.update` | `Admin\Course\CourseLearningOutcomeController@update` |
| 201 | `DELETE` | `/outcomes/{outcome}` | Delete a learning outcome | Admin | `admin.outcomes.destroy` | `Admin\Course\CourseLearningOutcomeController@destroy` |
| 202 | `PUT` | `/reviews/{review}` | Save a course review | Admin | `admin.reviews.update` | `Admin\Course\CourseReviewController@update` |
| 203 | `DELETE` | `/reviews/{review}` | Delete a course review | Admin | `admin.reviews.destroy` | `Admin\Course\CourseReviewController@destroy` |

## Admin: Batches

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 204 | `GET` | `/batches` | Batch list | Admin | `admin.batches.index` | `Admin\Batch\BatchController@index` |
| 205 | `POST` | `/batches` | Create a batch | Admin | `admin.batches.store` | `Admin\Batch\BatchController@store` |
| 206 | `GET` | `/batches/create` | New batch form | Admin | `admin.batches.create` | `Admin\Batch\BatchController@create` |
| 207 | `GET` | `/batches/{batch}` | One batch's page | Admin | `admin.batches.show` | `Admin\Batch\BatchController@show` |
| 208 | `PUT` | `/batches/{batch}` | Save a batch | Admin | `admin.batches.update` | `Admin\Batch\BatchController@update` |
| 209 | `DELETE` | `/batches/{batch}` | Delete a batch (only without classes, exams or assignments) | Admin | `admin.batches.destroy` | `Admin\Batch\BatchController@destroy` |
| 210 | `POST` | `/batches/{batch}/assignments` | Add an assignment to a batch | Admin | `admin.batch-assignments.store` | `Admin\Batch\BatchAssignmentController@store` |
| 211 | `POST` | `/batches/{batch}/classes` | Add a class to a batch | Admin | `admin.batch-classes.store` | `Admin\Batch\BatchClassController@store` |
| 212 | `GET` | `/batches/{batch}/edit` | Edit batch form | Admin | `admin.batches.edit` | `Admin\Batch\BatchController@edit` |
| 213 | `POST` | `/batches/{batch}/exams` | Add an exam to a batch | Admin | `admin.batch-exams.store` | `Admin\Batch\BatchExamController@store` |
| 214 | `POST` | `/batches/{batch}/settlements` | Settle an instructor's money for a batch | Admin | `admin.batch-settlements.store` | `Admin\Batch\InstructorFundController@store` |
| 215 | `PUT` | `/batch-classes/{schedule}` | Save a class | Admin | `admin.batch-classes.update` | `Admin\Batch\BatchClassController@update` |
| 216 | `DELETE` | `/batch-classes/{schedule}` | Delete a class | Admin | `admin.batch-classes.destroy` | `Admin\Batch\BatchClassController@destroy` |
| 217 | `GET` | `/batch-classes/{schedule}/attendance` | Attendance list of a class | Admin | `admin.batch-classes.attendance` | `Admin\Batch\AttendanceController@show` |
| 218 | `PUT` | `/batch-classes/{schedule}/attendance/{enrollment}` | Set one student's attendance | Admin | `admin.batch-classes.attendance.mark` | `Admin\Batch\AttendanceController@mark` |
| 219 | `PATCH` | `/batch-classes/{schedule}/held` | Mark a class as held, or undo it | Admin | `admin.batch-classes.held` | `Admin\Batch\BatchClassController@held` |
| 220 | `PUT` | `/batch-exams/{exam}` | Save an exam | Admin | `admin.batch-exams.update` | `Admin\Batch\BatchExamController@update` |
| 221 | `DELETE` | `/batch-exams/{exam}` | Delete an exam | Admin | `admin.batch-exams.destroy` | `Admin\Batch\BatchExamController@destroy` |
| 222 | `POST` | `/batch-exams/{exam}/absent-all` | Mark everyone without an answer absent | Admin | `admin.batch-exams.absent-all` | `Admin\Batch\SubmissionController@absentAll` |
| 223 | `POST` | `/batch-exams/{exam}/absent/{enrollment}` | Mark one student absent | Admin | `admin.batch-exams.absent` | `Admin\Batch\SubmissionController@absent` |
| 224 | `GET` | `/batch-exams/{exam}/answers` | Students' answers and marks | Admin | `admin.batch-exams.answers` | `Admin\Batch\SubmissionController@exam` |
| 225 | `GET` | `/batch-exams/{exam}/paper` | Open the exam paper | Admin | `admin.batch-exams.paper` | `Admin\Batch\BatchExamController@paper` |
| 226 | `PATCH` | `/batch-exams/{exam}/result` | Publish or hide the result | Admin | `admin.batch-exams.result` | `Admin\Batch\BatchExamController@result` |
| 227 | `PUT` | `/batch-assignments/{assignment}` | Save an assignment | Admin | `admin.batch-assignments.update` | `Admin\Batch\BatchAssignmentController@update` |
| 228 | `DELETE` | `/batch-assignments/{assignment}` | Delete an assignment | Admin | `admin.batch-assignments.destroy` | `Admin\Batch\BatchAssignmentController@destroy` |
| 229 | `GET` | `/batch-assignments/{assignment}/file` | Open the assignment file | Admin | `admin.batch-assignments.file` | `Admin\Batch\BatchAssignmentController@file` |
| 230 | `GET` | `/batch-assignments/{assignment}/submissions` | Students' submissions and marks | Admin | `admin.batch-assignments.submissions` | `Admin\Batch\SubmissionController@assignment` |
| 231 | `DELETE` | `/results/{result}/absent` | Remove an absent mark | Admin | `admin.results.absent.destroy` | `Admin\Batch\SubmissionController@undoAbsent` |
| 232 | `GET` | `/results/{result}/file` | Open the student's submitted file | Admin | `admin.results.file` | `Admin\Batch\SubmissionController@file` |
| 233 | `PATCH` | `/results/{result}/grade` | Save marks and feedback | Admin | `admin.results.grade` | `Admin\Batch\SubmissionController@grade` |
| 234 | `GET` | `/enrollments/{enrollment}` | One enrollment's page | Admin | `admin.enrollments.show` | `Admin\Batch\EnrollmentController@show` |
| 235 | `POST` | `/enrollments/{enrollment}/extend` | Give more access time | Admin | `admin.enrollments.extend` | `Admin\Batch\EnrollmentController@extend` |
| 236 | `POST` | `/enrollments/{enrollment}/items/{item}/excuse` | Excuse an item so it doesn't count against progress | Admin | `admin.enrollments.excuse` | `Admin\Batch\EnrollmentController@excuse` |
| 237 | `DELETE` | `/enrollments/{enrollment}/items/{item}/excuse` | Remove the excuse | Admin | `admin.enrollments.unexcuse` | `Admin\Batch\EnrollmentController@unexcuse` |
| 238 | `GET` | `/certificates` | Certificate list | Admin | `admin.certificates.index` | `Admin\Batch\CertificateController@index` |
| 239 | `GET` | `/certificates/{certificate}` | One certificate | Admin | `admin.certificates.show` | `Admin\Batch\CertificateController@show` |
| 240 | `PATCH` | `/certificates/{certificate}/name` | Change the name on a certificate | Admin | `admin.certificates.rename` | `Admin\Batch\CertificateController@rename` |
| 241 | `POST` | `/certificates/{certificate}/reject` | Reject a certificate; its page and PDF stop opening | Admin | `admin.certificates.reject` | `Admin\Batch\CertificateController@reject` |
| 242 | `DELETE` | `/certificates/{certificate}/reject` | Restore a rejected certificate | Admin | `admin.certificates.restore` | `Admin\Batch\CertificateController@restore` |
| 243 | `POST` | `/certificates/{certificate}/resend` | Send the certificate again by email or SMS | Admin | `admin.certificates.resend` | `Admin\Batch\CertificateController@resend` |

## Admin: Sales

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 244 | `GET` | `/orders` | Order list | Admin | `admin.orders.index` | `Admin\Sales\OrderController@index` |
| 245 | `POST` | `/orders` | Create an order for a student | Admin | `admin.orders.store` | `Admin\Sales\OrderController@store` |
| 246 | `GET` | `/orders/create` | New order form | Admin | `admin.orders.create` | `Admin\Sales\OrderController@create` |
| 247 | `POST` | `/orders/quote` | Calculate the bill before ordering (JSON, saves nothing) | Admin | `admin.orders.quote` | `Admin\Sales\OrderController@quote` |
| 248 | `GET` | `/orders/{order}` | One order with its dues and payments | Admin | `admin.orders.show` | `Admin\Sales\OrderController@show` |
| 249 | `GET` | `/payments` | Payment list | Admin | `admin.payments.index` | `Admin\Sales\PaymentVerificationController@index` |
| 250 | `POST` | `/payments` | Record a payment | Admin | `admin.payments.store` | `Admin\Sales\RecordPaymentController@store` |
| 251 | `GET` | `/payments/create` | Record payment form | Admin | `admin.payments.create` | `Admin\Sales\RecordPaymentController@create` |
| 252 | `GET` | `/payments/{payment}` | One payment | Admin | `admin.payments.show` | `Admin\Sales\PaymentVerificationController@show` |
| 253 | `PATCH` | `/payments/{payment}/reject` | Reject a payment | Admin | `admin.payments.reject` | `Admin\Sales\PaymentVerificationController@reject` |
| 254 | `PATCH` | `/payments/{payment}/verify` | Verify a payment | Admin | `admin.payments.verify` | `Admin\Sales\PaymentVerificationController@verify` |
| 255 | `GET` | `/payment-accounts` | Payment account list | Admin | `admin.payment-accounts.index` | `Admin\Sales\PaymentAccountController@index` |
| 256 | `POST` | `/payment-accounts` | Add a payment account | Admin | `admin.payment-accounts.store` | `Admin\Sales\PaymentAccountController@store` |
| 257 | `PUT` | `/payment-accounts/{account}` | Save a payment account | Admin | `admin.payment-accounts.update` | `Admin\Sales\PaymentAccountController@update` |
| 258 | `DELETE` | `/payment-accounts/{account}` | Delete a payment account (only without payments) | Admin | `admin.payment-accounts.destroy` | `Admin\Sales\PaymentAccountController@destroy` |
| 259 | `PATCH` | `/payment-accounts/{account}/toggle` | Show or hide a payment account for students | Admin | `admin.payment-accounts.toggle` | `Admin\Sales\PaymentAccountController@toggle` |
| 260 | `GET` | `/combos` | Combo list | Admin | `admin.combos.index` | `Admin\Sales\PaymentComboController@index` |
| 261 | `POST` | `/combos` | Create a combo | Admin | `admin.combos.store` | `Admin\Sales\PaymentComboController@store` |
| 262 | `GET` | `/combos/create` | New combo form | Admin | `admin.combos.create` | `Admin\Sales\PaymentComboController@create` |
| 263 | `PUT` | `/combos/{combo}` | Save a combo | Admin | `admin.combos.update` | `Admin\Sales\PaymentComboController@update` |
| 264 | `DELETE` | `/combos/{combo}` | Delete a combo (only if never ordered) | Admin | `admin.combos.destroy` | `Admin\Sales\PaymentComboController@destroy` |
| 265 | `GET` | `/combos/{combo}/edit` | Edit combo form | Admin | `admin.combos.edit` | `Admin\Sales\PaymentComboController@edit` |
| 266 | `GET` | `/vouchers` | Voucher list | Admin | `admin.vouchers.index` | `Admin\Sales\PaymentVoucherController@index` |
| 267 | `POST` | `/vouchers` | Create a voucher | Admin | `admin.vouchers.store` | `Admin\Sales\PaymentVoucherController@store` |
| 268 | `DELETE` | `/vouchers/{voucher}` | Delete an unused voucher | Admin | `admin.vouchers.destroy` | `Admin\Sales\PaymentVoucherController@destroy` |
| 269 | `PATCH` | `/vouchers/{voucher}/cancel` | Cancel an active, unused voucher | Admin | `admin.vouchers.cancel` | `Admin\Sales\PaymentVoucherController@cancel` |
| 270 | `POST` | `/vouchers/{voucher}/resend` | Email the voucher again | Admin | `admin.vouchers.resend` | `Admin\Sales\PaymentVoucherController@resend` |
| 271 | `POST` | `/invoices/{invoice}/resend` | Send the invoice again by email or SMS | Admin | `admin.invoices.resend` | `Admin\Sales\InvoiceController@resend` |

## Admin: Payouts

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 272 | `GET` | `/payout/requests` | Payout request list | Admin | `admin.payout-requests.index` | `Admin\Payout\PayoutRequestController@index` |
| 273 | `GET` | `/payout/requests/{type}/{payout}` | One payout request | Admin | `admin.payout-requests.show` | `Admin\Payout\PayoutRequestController@show` |
| 274 | `PATCH` | `/payout/requests/{type}/{payout}/pay` | Mark as paid, with the TrxID | Admin | `admin.payout-requests.pay` | `Admin\Payout\PayoutDecisionController@pay` |
| 275 | `PATCH` | `/payout/requests/{type}/{payout}/reject` | Reject; the money returns to their balance | Admin | `admin.payout-requests.reject` | `Admin\Payout\PayoutDecisionController@reject` |
| 276 | `GET` | `/payout/settings` | Payout settings page | Admin | `admin.payout-settings.edit` | `Admin\Payout\PayoutSettingController@edit` |
| 277 | `PUT` | `/payout/settings` | Save payout settings | Admin | `admin.payout-settings.update` | `Admin\Payout\PayoutSettingController@update` |

## Admin: Communication and support

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 278 | `GET` | `/communication/email` | Write email page | Admin | `admin.communication.email.create` | `Admin\Communication\EmailComposerController@create` |
| 279 | `POST` | `/communication/email` | Send an email | Admin | `admin.communication.email.send` | `Admin\Communication\EmailComposerController@send` |
| 280 | `POST` | `/communication/email/image` | Upload an image for an email | Admin | `admin.communication.email.image` | `Admin\Communication\EmailComposerController@uploadImage` |
| 281 | `GET` | `/communication/sms` | Write SMS page | Admin | `admin.communication.sms.create` | `Admin\Communication\SmsComposerController@create` |
| 282 | `POST` | `/communication/sms` | Send an SMS | Admin | `admin.communication.sms.send` | `Admin\Communication\SmsComposerController@send` |
| 283 | `GET` | `/communication/softphone` | Softphone page | Admin | `admin.communication.softphone.index` | `Illuminate\Routing\ViewController` |
| 284 | `GET` | `/support` | Support ticket list | Admin | `admin.support.index` | `Admin\Communication\SupportTicketController@index` |
| 285 | `GET` | `/support/attachments/{attachment}` | Open a ticket attachment | Admin | `admin.support.attachment` | `Admin\Communication\SupportTicketController@attachment` |
| 286 | `GET` | `/support/{ticket}` | One ticket (marks it as read) | Admin | `admin.support.show` | `Admin\Communication\SupportTicketController@show` |
| 287 | `POST` | `/support/{ticket}/close` | Close a ticket | Admin | `admin.support.close` | `Admin\Communication\SupportTicketController@close` |
| 288 | `POST` | `/support/{ticket}/replies` | Reply to a ticket | Admin | `admin.support.reply` | `Admin\Communication\SupportTicketController@reply` |

## Admin: Website

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 289 | `GET` | `/website/hero` | Hero slide list | Admin | `admin.website.hero.index` | `Admin\Website\HeroContentController@index` |
| 290 | `POST` | `/website/hero` | Add a hero slide | Admin | `admin.website.hero.store` | `Admin\Website\HeroContentController@store` |
| 291 | `GET` | `/website/hero-settings` | Hero settings page | Admin | `admin.website.hero-settings.edit` | `Admin\Website\HeroSettingController@edit` |
| 292 | `PUT` | `/website/hero-settings` | Save hero settings | Admin | `admin.website.hero-settings.update` | `Admin\Website\HeroSettingController@update` |
| 293 | `PUT` | `/website/hero/{hero}` | Save a hero slide | Admin | `admin.website.hero.update` | `Admin\Website\HeroContentController@update` |
| 294 | `DELETE` | `/website/hero/{hero}` | Delete a hero slide | Admin | `admin.website.hero.destroy` | `Admin\Website\HeroContentController@destroy` |
| 295 | `PATCH` | `/website/hero/{hero}/toggle` | Show or hide a hero slide | Admin | `admin.website.hero.toggle` | `Admin\Website\HeroContentController@toggle` |
| 296 | `GET` | `/website/popups` | Popup list | Admin | `admin.website.popups.index` | `Admin\Website\PopupController@index` |
| 297 | `POST` | `/website/popups` | Add a popup | Admin | `admin.website.popups.store` | `Admin\Website\PopupController@store` |
| 298 | `PUT` | `/website/popups/{popup}` | Save a popup | Admin | `admin.website.popups.update` | `Admin\Website\PopupController@update` |
| 299 | `DELETE` | `/website/popups/{popup}` | Delete a popup | Admin | `admin.website.popups.destroy` | `Admin\Website\PopupController@destroy` |
| 300 | `PATCH` | `/website/popups/{popup}/toggle` | Turn a popup on or off | Admin | `admin.website.popups.toggle` | `Admin\Website\PopupController@toggle` |

## Admin: Security

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 301 | `GET` | `/security/device-limits` | Device limits page | Admin | `admin.device-limits.index` | `Admin\Security\DeviceLimitController@index` |
| 302 | `PUT` | `/security/device-limits/{type}` | Save the device limit for a user type | Admin | `admin.device-limits.update` | `Admin\Security\DeviceLimitController@update` |
| 303 | `GET` | `/security/login-info` | Login history | Admin | `admin.login-infos.index` | `Admin\Security\LoginInfoController@index` |
| 304 | `GET` | `/security/login-info/{loginInfo}/location` | Location of a login's IP (JSON) | Admin | `admin.login-infos.location` | `Admin\Security\LoginInfoController@location` |

## Admin: System

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 305 | `GET` | `/system/file-types` | Allowed file types | Admin | `admin.file-types.index` | `Admin\System\FileTypeController@index` |
| 306 | `POST` | `/system/file-types` | Add a file type | Admin | `admin.file-types.store` | `Admin\System\FileTypeController@store` |
| 307 | `PUT PATCH` | `/system/file-types/{fileType}` | Save a file type | Admin | `admin.file-types.update` | `Admin\System\FileTypeController@update` |
| 308 | `DELETE` | `/system/file-types/{fileType}` | Delete a file type | Admin | `admin.file-types.destroy` | `Admin\System\FileTypeController@destroy` |
| 309 | `GET` | `/system/google-meet` | Google Meet settings page | Admin | `admin.google-meet.index` | `Admin\System\GoogleMeetController@index` |
| 310 | `DELETE` | `/system/google-meet` | Disconnect the Google account | Admin | `admin.google-meet.disconnect` | `Admin\System\GoogleMeetController@disconnect` |
| 311 | `GET` | `/system/google-meet/callback` | Google returns here after sign-in | Admin | `admin.google-meet.callback` | `Admin\System\GoogleMeetController@callback` |
| 312 | `PUT` | `/system/google-meet/client` | Save the Google client ID and secret | Admin | `admin.google-meet.client` | `Admin\System\GoogleMeetController@saveClient` |
| 313 | `GET` | `/system/google-meet/connect` | Go to Google's sign-in page | Admin | `admin.google-meet.connect` | `Admin\System\GoogleMeetController@connect` |
| 314 | `POST` | `/system/google-meet/link` | Create a new Google Meet link (JSON) | Admin | `admin.google-meet.link` | `Admin\System\GoogleMeetController@link` |
| 315 | `GET` | `/system/logs` | Logs page | Admin | `admin.logs.index` | `Admin\System\LogController@index` |
| 316 | `GET` | `/system/meta-pixel` | Meta Pixel settings page | Admin | `admin.meta-pixel.edit` | `Admin\System\MetaPixelController@edit` |
| 317 | `PUT` | `/system/meta-pixel` | Save Meta Pixel settings | Admin | `admin.meta-pixel.update` | `Admin\System\MetaPixelController@update` |
| 318 | `GET` | `/system/security-check` | Security check page | Admin | `admin.security-check.index` | `Admin\System\SecurityCheckController@index` |
| 319 | `POST` | `/system/security-check/check/{check}` | Run one security check | Admin | `admin.security-check.check` | `Admin\System\SecurityCheckController@check` |
| 320 | `POST` | `/system/security-check/files` | Scan the next group of files | Admin | `admin.security-check.files` | `Admin\System\SecurityCheckController@files` |
| 321 | `DELETE` | `/system/security-check/quarantine/{quarantine}` | Delete a quarantined file for good | Admin | `admin.security-check.destroy` | `Admin\System\SecurityCheckController@destroy` |
| 322 | `POST` | `/system/security-check/quarantine/{quarantine}/restore` | Put a quarantined file back | Admin | `admin.security-check.restore` | `Admin\System\SecurityCheckController@restore` |
| 323 | `POST` | `/system/security-check/start` | Start a file scan | Admin | `admin.security-check.start` | `Admin\System\SecurityCheckController@start` |
| 324 | `GET` | `/system/server` | Server information page | Admin | `admin.server.index` | `Admin\System\ServerController@index` |
| 325 | `GET` | `/system/sms` | SMS settings page | Admin | `admin.sms-settings.edit` | `Admin\System\SmsSettingController@edit` |
| 326 | `PUT` | `/system/sms` | Save SMS settings | Admin | `admin.sms-settings.update` | `Admin\System\SmsSettingController@update` |
| 327 | `GET` | `/system/sms/balance` | SMS balance (JSON) | Admin | `admin.sms-settings.balance` | `Admin\System\SmsSettingController@balance` |

## File upload

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 328 | `POST` | `/chunkit/initiate` | Start an upload | Admin | `chunkit.initiate` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@initiate` |
| 329 | `POST` | `/chunkit/{uploadId}/chunk` | Send one part of the file | Admin | `chunkit.chunk` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@chunk` |
| 330 | `POST` | `/chunkit/{uploadId}/complete` | Finish and join the parts | Admin | `chunkit.complete` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@complete` |
| 331 | `GET` | `/chunkit/{uploadId}/status` | Upload progress, to continue after a break | Admin | `chunkit.status` | `Muhpuc40\Chunkit\Http\Controllers\ChunkController@status` |

## Invoices

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 332 | `GET` | `/invoice/{token}` | Invoice page | No | `invoice.show` | `InvoiceController@show` |
| 333 | `GET` | `/invoice/{token}/download` | Download the invoice PDF | No | `invoice.download` | `InvoiceController@download` |

## Media links

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 334 | `GET` | `/media/assignment/{assignment}/{enrollment}` | Open an assignment file | Signed link | `student.media.assignment` | `StudentMediaController@assignment` |
| 335 | `GET` | `/media/content/{content}` | Free preview video | Signed link | `content.preview` | `ContentFileController` |
| 336 | `GET` | `/media/exam-paper/{exam}/{enrollment}` | Open the exam paper, once the exam has started | Signed link | `student.media.exam-paper` | `StudentMediaController@examPaper` |
| 337 | `GET` | `/media/resource/{resource}/{enrollment}` | Open a course resource | Signed link | `student.media.resource` | `StudentMediaController@resource` |
| 338 | `GET` | `/media/stream/{content}/{enrollment}` | Play an enrolled student's video | Signed link | `student.media.content` | `StudentMediaController@content` |
| 339 | `GET` | `/media/submission/{result}` | Open the student's own submitted file | Signed link | `student.media.submission` | `StudentMediaController@submission` |

## Framework

| # | Method | Path | What it does | Login | Route name | Controller |
|---|---|---|---|---|---|---|
| 340 | `GET POST` | `/broadcasting/auth` | Check access to a live channel (Reverb) | Session | - | `Illuminate\Broadcasting\BroadcastController@authenticate` |
| 341 | `GET` | `/sanctum/csrf-cookie` | Set the CSRF cookie (Sanctum) | No | `sanctum.csrf-cookie` | `Laravel\Sanctum\Http\Controllers\CsrfCookieController@show` |
| 342 | `GET` | `/storage/{path}` | Open a local storage file by signed link | Signed link | `storage.local` | `Closure` |
| 343 | `PUT` | `/storage/{path}` | Upload a local storage file by signed link | Signed link | `storage.local.upload` | `Closure` |
| 344 | `GET` | `/up` | Health check | No | - | `Closure` |
