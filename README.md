# Django\

Microsoft Windows [Version 10.0.19045.4651]
(c) Microsoft Corporation. All rights reserved.

C:\Users\Public\DJANGO PROJECT>python -m venv venv

C:\Users\Public\DJANGO PROJECT>.\venv\scripts\activate

(venv) C:\Users\Public\DJANGO PROJECT>pip install django
Collecting django
  Downloading django-6.0.1-py3-none-any.whl.metadata (3.9 kB)
Collecting asgiref>=3.9.1 (from django)
  Downloading asgiref-3.11.0-py3-none-any.whl.metadata (9.3 kB)
Collecting sqlparse>=0.5.0 (from django)
  Downloading sqlparse-0.5.5-py3-none-any.whl.metadata (4.7 kB)
Collecting tzdata (from django)
  Downloading tzdata-2025.3-py2.py3-none-any.whl.metadata (1.4 kB)
Downloading django-6.0.1-py3-none-any.whl (8.3 MB)
   ---------------------------------------- 8.3/8.3 MB 614.1 kB/s eta 0:00:00
Downloading asgiref-3.11.0-py3-none-any.whl (24 kB)
Downloading sqlparse-0.5.5-py3-none-any.whl (46 kB)
   ---------------------------------------- 46.1/46.1 kB 1.2 MB/s eta 0:00:00
Downloading tzdata-2025.3-py2.py3-none-any.whl (348 kB)
   ---------------------------------------- 348.5/348.5 kB 1.8 MB/s eta 0:00:00
Installing collected packages: tzdata, sqlparse, asgiref, django
Successfully installed asgiref-3.11.0 django-6.0.1 sqlparse-0.5.5 tzdata-2025.3

[notice] A new release of pip is available: 24.0 -> 25.3
[notice] To update, run: python.exe -m pip install --upgrade pip

(venv) C:\Users\Public\DJANGO PROJECT> python -m django --version
6.0.1

(venv) C:\Users\Public\DJANGO PROJECT>django-admin StartProject conf .
No Django settings specified.
Unknown command: 'StartProject'. Did you mean startproject?
Type 'django-admin help' for usage.

(venv) C:\Users\Public\DJANGO PROJECT>django-admin startproject conf .

(venv) C:\Users\Public\DJANGO PROJECT>python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).

You have 18 unapplied migration(s). Your project may not work properly until you apply the migrations for app(s): admin, auth, contenttypes, sessions.
Run 'python manage.py migrate' to apply them.
January 06, 2026 - 17:22:28
Django version 6.0.1, using settings 'conf.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/6.0/howto/deployment/
[06/Jan/2026 17:24:15] "GET / HTTP/1.1" 200 12068
Not Found: /favicon.ico
[06/Jan/2026 17:24:16] "GET /favicon.ico HTTP/1.1" 404 2206

(venv) C:\Users\Public\DJANGO PROJECT> http://127.0.0.1:8000/http://127.0.0.1:8000/e
'http:' is not recognized as an internal or external command,
operable program or batch file.

(venv) C:\Users\Public\DJANGO PROJECT>
(venv) C:\Users\Public\DJANGO PROJECT> bgb
'bgb' is not recognized as an internal or external command,
operable program or batch file.

(venv) C:\Users\Public\DJANGO PROJECT>python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying auth.0012_alter_user_first_name_max_length... OK
  Applying sessions.0001_initial... OK

(venv) C:\Users\Public\DJANGO PROJECT>python manage.py createsuperuser
Username (leave blank to use 'admin'):
Email address:
Password:
Password (again):
This password is too short. It must contain at least 8 characters.
Bypass password validation and create user anyway? [y/N]:
Password:
Password (again):
Superuser created successfully.

(venv) C:\Users\Public\DJANGO PROJECT>python manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
January 06, 2026 - 17:38:02
Django version 6.0.1, using settings 'conf.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/6.0/howto/deployment/
[06/Jan/2026 17:38:09] "GET / HTTP/1.1" 200 12068
[06/Jan/2026 17:38:13] "GET / HTTP/1.1" 200 12068
[06/Jan/2026 17:38:23] "GET / HTTP/1.1" 200 12068
[06/Jan/2026 17:39:35] "GET /admin HTTP/1.1" 301 0
[06/Jan/2026 17:39:35] "GET /admin/ HTTP/1.1" 302 0
[06/Jan/2026 17:39:35] "GET /admin/login/?next=/admin/ HTTP/1.1" 200 4080
[06/Jan/2026 17:39:35] "GET /static/admin/css/dark_mode.css HTTP/1.1" 200 3538
[06/Jan/2026 17:39:35] "GET /static/admin/css/nav_sidebar.css HTTP/1.1" 200 2810
[06/Jan/2026 17:39:35] "GET /static/admin/css/base.css HTTP/1.1" 200 23100
[06/Jan/2026 17:39:35] "GET /static/admin/css/login.css HTTP/1.1" 200 951
[06/Jan/2026 17:39:35] "GET /static/admin/css/responsive.css HTTP/1.1" 200 16273
[06/Jan/2026 17:39:35] "GET /static/admin/js/theme.js HTTP/1.1" 200 1653
[06/Jan/2026 17:39:35] "GET /static/admin/js/nav_sidebar.js HTTP/1.1" 200 3063
[06/Jan/2026 17:39:55] "POST /admin/login/?next=/admin/ HTTP/1.1" 200 4266
[06/Jan/2026 17:40:05] "POST /admin/login/?next=/admin/ HTTP/1.1" 200 4248
[06/Jan/2026 17:40:12] "POST /admin/login/?next=/admin/ HTTP/1.1" 302 0
[06/Jan/2026 17:40:12] "GET /admin/ HTTP/1.1" 200 6021
[06/Jan/2026 17:40:12] "GET /static/admin/css/dashboard.css HTTP/1.1" 200 441
[06/Jan/2026 17:40:12] "GET /static/admin/img/icon-changelink.svg HTTP/1.1" 200 978
[06/Jan/2026 17:40:12] "GET /static/admin/img/icon-addlink.svg HTTP/1.1" 200 593
[06/Jan/2026 17:40:55] "GET / HTTP/1.1" 200 12068
[06/Jan/2026 17:41:51] "GET /admin/ HTTP/1.1" 200 6021
[06/Jan/2026 17:42:06] "GET /admin/auth/user/add/ HTTP/1.1" 200 12010
[06/Jan/2026 17:42:06] "GET /static/admin/css/base.css HTTP/1.1" 304 0
[06/Jan/2026 17:42:06] "GET /static/admin/css/dark_mode.css HTTP/1.1" 304 0
[06/Jan/2026 17:42:06] "GET /static/admin/css/nav_sidebar.css HTTP/1.1" 304 0
[06/Jan/2026 17:42:06] "GET /static/admin/js/theme.js HTTP/1.1" 304 0
[06/Jan/2026 17:42:06] "GET /static/admin/css/responsive.css HTTP/1.1" 304 0
[06/Jan/2026 17:42:06] "GET /static/admin/css/unusable_password_field.css HTTP/1.1" 200 663
[06/Jan/2026 17:42:06] "GET /static/admin/css/forms.css HTTP/1.1" 200 8788
[06/Jan/2026 17:42:06] "GET /static/admin/js/jquery.init.js HTTP/1.1" 200 347
[06/Jan/2026 17:42:06] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:42:06] "GET /static/admin/js/core.js HTTP/1.1" 200 6208
[06/Jan/2026 17:42:06] "GET /static/admin/js/admin/RelatedObjectLookups.js HTTP/1.1" 200 9777
[06/Jan/2026 17:42:06] "GET /static/admin/css/widgets.css HTTP/1.1" 200 11811
[06/Jan/2026 17:42:06] "GET /static/admin/js/actions.js HTTP/1.1" 200 8076
[06/Jan/2026 17:42:06] "GET /static/admin/js/urlify.js HTTP/1.1" 200 7887
[06/Jan/2026 17:42:06] "GET /static/admin/js/prepopulate.js HTTP/1.1" 200 1531
[06/Jan/2026 17:42:06] "GET /static/admin/js/prepopulate_init.js HTTP/1.1" 200 586
[06/Jan/2026 17:42:06] "GET /static/admin/js/vendor/jquery/jquery.js HTTP/1.1" 200 285314
[06/Jan/2026 17:42:06] "GET /static/admin/js/nav_sidebar.js HTTP/1.1" 304 0
[06/Jan/2026 17:42:06] "GET /static/admin/js/change_form.js HTTP/1.1" 200 606
[06/Jan/2026 17:42:06] "GET /static/admin/js/vendor/xregexp/xregexp.js HTTP/1.1" 200 325171
[06/Jan/2026 17:42:11] "GET /admin/auth/group/add/ HTTP/1.1" 200 11400
[06/Jan/2026 17:42:11] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:42:11] "GET /static/admin/js/SelectBox.js HTTP/1.1" 200 4530
[06/Jan/2026 17:42:11] "GET /static/admin/js/SelectFilter2.js HTTP/1.1" 200 16428
[06/Jan/2026 17:42:11] "GET /static/admin/img/search.svg HTTP/1.1" 200 607
[06/Jan/2026 17:42:11] "GET /static/admin/img/selector-icons.svg HTTP/1.1" 200 2387
[06/Jan/2026 17:42:12] "GET /admin/auth/user/add/ HTTP/1.1" 200 12010
[06/Jan/2026 17:42:12] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:42:24] "GET /admin/auth/user/add/ HTTP/1.1" 200 12010
[06/Jan/2026 17:42:24] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:44:05] "POST /admin/auth/user/add/ HTTP/1.1" 302 0
[06/Jan/2026 17:44:05] "GET /admin/auth/user/2/change/ HTTP/1.1" 200 22422
[06/Jan/2026 17:44:05] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:44:05] "GET /static/admin/js/admin/DateTimeShortcuts.js HTTP/1.1" 200 19698
[06/Jan/2026 17:44:05] "GET /static/admin/js/calendar.js HTTP/1.1" 200 9159
[06/Jan/2026 17:44:05] "GET /static/admin/img/icon-addlink.svg HTTP/1.1" 304 0
[06/Jan/2026 17:44:06] "GET /static/admin/img/icon-yes-dark.svg HTTP/1.1" 200 558
[06/Jan/2026 17:44:06] "GET /static/admin/img/icon-calendar.svg HTTP/1.1" 200 1112
[06/Jan/2026 17:44:06] "GET /static/admin/img/icon-clock.svg HTTP/1.1" 200 805
[06/Jan/2026 17:44:47] "GET /static/admin/img/calendar-icons.svg HTTP/1.1" 200 1320
[06/Jan/2026 17:45:06] "POST /admin/auth/user/2/change/ HTTP/1.1" 302 0
[06/Jan/2026 17:45:06] "GET /admin/auth/user/ HTTP/1.1" 200 12275
[06/Jan/2026 17:45:06] "GET /static/admin/css/base.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/css/dark_mode.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/theme.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/css/nav_sidebar.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/core.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/vendor/jquery/jquery.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/css/responsive.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/jquery.init.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/actions.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/admin/RelatedObjectLookups.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:45:06] "GET /static/admin/js/prepopulate.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/css/changelists.css HTTP/1.1" 200 7501
[06/Jan/2026 17:45:06] "GET /static/admin/js/urlify.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/vendor/xregexp/xregexp.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/img/search.svg HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/img/icon-yes.svg HTTP/1.1" 200 558
[06/Jan/2026 17:45:06] "GET /static/admin/js/nav_sidebar.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:06] "GET /static/admin/js/filters.js HTTP/1.1" 200 978
[06/Jan/2026 17:45:06] "GET /static/admin/img/tooltag-add.svg HTTP/1.1" 200 593
[06/Jan/2026 17:45:06] "GET /static/admin/img/icon-viewlink.svg HTTP/1.1" 200 928
[06/Jan/2026 17:45:06] "GET /static/admin/img/sorting-icons.svg HTTP/1.1" 200 1761
[06/Jan/2026 17:45:12] "GET /admin/auth/user/2/change/ HTTP/1.1" 200 22304
[06/Jan/2026 17:45:12] "GET /static/admin/css/forms.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:12] "GET /static/admin/js/SelectFilter2.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:12] "GET /static/admin/js/SelectBox.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:12] "GET /static/admin/js/prepopulate_init.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:12] "GET /static/admin/css/widgets.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:12] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:45:12] "GET /static/admin/js/change_form.js HTTP/1.1" 304 0
[06/Jan/2026 17:45:12] "GET /static/admin/img/selector-icons.svg HTTP/1.1" 304 0
[06/Jan/2026 17:45:18] "GET /admin/auth/ HTTP/1.1" 200 6041
[06/Jan/2026 17:45:18] "GET /static/admin/css/dashboard.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:19] "POST /admin/logout/ HTTP/1.1" 200 3475
[06/Jan/2026 17:45:23] "GET /admin/ HTTP/1.1" 302 0
[06/Jan/2026 17:45:23] "GET /admin/login/?next=/admin/ HTTP/1.1" 200 4080
[06/Jan/2026 17:45:23] "GET /static/admin/css/login.css HTTP/1.1" 304 0
[06/Jan/2026 17:45:32] "POST /admin/login/?next=/admin/ HTTP/1.1" 200 4259
[06/Jan/2026 17:45:51] "POST /admin/login/?next=/admin/ HTTP/1.1" 302 0
[06/Jan/2026 17:45:51] "GET /admin/ HTTP/1.1" 200 6019
[06/Jan/2026 17:46:25] "GET /admin/auth/ HTTP/1.1" 200 6039
[06/Jan/2026 17:46:35] "GET /admin/auth/group/ HTTP/1.1" 200 8009
[06/Jan/2026 17:46:35] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:46:37] "GET /admin/auth/ HTTP/1.1" 200 6039
[06/Jan/2026 17:46:46] "POST /admin/logout/ HTTP/1.1" 200 3475
[06/Jan/2026 17:46:48] "GET /admin/ HTTP/1.1" 302 0
[06/Jan/2026 17:46:48] "GET /admin/login/?next=/admin/ HTTP/1.1" 200 4080
[06/Jan/2026 17:47:08] "POST /admin/login/?next=/admin/ HTTP/1.1" 302 0
[06/Jan/2026 17:47:08] "GET /admin/ HTTP/1.1" 200 6733
[06/Jan/2026 17:47:20] "GET /admin/auth/user/2/change/ HTTP/1.1" 200 22304
[06/Jan/2026 17:47:20] "GET /static/admin/js/calendar.js HTTP/1.1" 304 0
[06/Jan/2026 17:47:20] "GET /static/admin/js/admin/DateTimeShortcuts.js HTTP/1.1" 304 0
[06/Jan/2026 17:47:20] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:47:20] "GET /static/admin/img/icon-addlink.svg HTTP/1.1" 304 0
[06/Jan/2026 17:47:20] "GET /static/admin/img/icon-calendar.svg HTTP/1.1" 304 0
[06/Jan/2026 17:47:20] "GET /static/admin/img/icon-clock.svg HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "POST /admin/auth/user/2/change/ HTTP/1.1" 302 0
[06/Jan/2026 17:48:21] "GET /admin/auth/user/ HTTP/1.1" 200 12275
[06/Jan/2026 17:48:21] "GET /static/admin/css/base.css HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/css/dark_mode.css HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/theme.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/css/changelists.css HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/css/nav_sidebar.css HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/css/responsive.css HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/vendor/jquery/jquery.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/core.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/jquery.init.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/actions.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/admin/RelatedObjectLookups.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/urlify.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/prepopulate.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:48:21] "GET /static/admin/js/vendor/xregexp/xregexp.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/img/search.svg HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/img/icon-yes.svg HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/filters.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/js/nav_sidebar.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:21] "GET /static/admin/img/icon-yes-dark.svg HTTP/1.1" 304 0
[06/Jan/2026 17:48:25] "GET /admin/auth/group/add/ HTTP/1.1" 200 11400
[06/Jan/2026 17:48:25] "GET /static/admin/css/forms.css HTTP/1.1" 304 0
[06/Jan/2026 17:48:25] "GET /static/admin/js/SelectFilter2.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:25] "GET /static/admin/js/SelectBox.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:25] "GET /static/admin/js/prepopulate_init.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:25] "GET /static/admin/css/widgets.css HTTP/1.1" 304 0
[06/Jan/2026 17:48:25] "GET /admin/jsi18n/ HTTP/1.1" 200 3342
[06/Jan/2026 17:48:25] "GET /static/admin/js/change_form.js HTTP/1.1" 304 0
[06/Jan/2026 17:48:25] "GET /static/admin/img/selector-icons.svg HTTP/1.1" 304 0
