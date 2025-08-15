# 🔹 جدول کامل Regex در `re_path` برای Django (فارسی)

| کاراکتر / ترکیب | توضیح دقیق | مثال در `re_path` | نتیجه / کاربرد |
|-----------------|------------|-----------------|----------------|
| `^` | مشخص‌کننده **شروع رشته** | `re_path(r'^blog/', views.blog_home)` | URL باید با `blog/` شروع شود |
| `$` | مشخص‌کننده **پایان رشته** | `re_path(r'^blog/$', views.blog_home)` | URL باید دقیقاً `blog/` باشد، بدون مسیر اضافی |
| `.` | هر کاراکتر **به جز `/`** | `re_path(r'^user/.+/$', views.user_profile)` | هر URL بعد از `user/` که حداقل یک کاراکتر داشته باشد |
| `*` | صفر یا بیشتر occurrence | `re_path(r'^page.*$', views.page_view)` | page, page1, pageXYZ (صفر یا بیشتر کاراکتر بعد از page) |
| `+` | یک یا بیشتر occurrence | `re_path(r'^item/.+/$', views.item_detail)` | item/1/, item/abc/ (حداقل یک occurrence) |
| `?` | صفر یا یک occurrence | `re_path(r'^archive/?$', views.archive)` | archive یا archive/ (وجود یا عدم وجود `/` اختیاری است) |
| `{n}` | دقیقا n بار occurrence | `re_path(r'^year/[0-9]{4}/$', views.year_archive)` | year/2025/ (دقیقاً 4 رقم) |
| `{n,m}` | بین n تا m بار occurrence | `re_path(r'^code/[0-9]{2,5}/$', views.code_view)` | code/12/ تا code/12345/ |
| `[]` | مجموعه کاراکترها | `re_path(r'^color/[rgb]/$', views.color_view)` | color/r/, color/g/, color/b/ |
| `[^]` | منفی مجموعه | `re_path(r'^item/[^0]/$', views.item_view)` | item/1/ ولی نه item/0/ |
| `\d` | رقم | `re_path(r'^item/\d+/$', views.item_detail)` | item/123/ (هر تعداد رقم) |
| `\D` | غیر رقم | `re_path(r'^item/\D+/$', views.item_text)` | item/abc/ (هر تعداد غیر رقم) |
| `\w` | حرف، عدد یا `_` | `re_path(r'^user/\w+/$', views.user_profile)` | user/Alice_1/ |
| `\W` | غیر حرف و عدد | `re_path(r'^special/\W+/$', views.special_view)` | special/!@#/ |
| `()` | **گروه‌بندی Capturing** | `re_path(r'^article/(\d+)/$', views.article_detail)` | شماره مقاله به view ارسال می‌شود |
| `(?P<name>...)` | **Named Group** | `re_path(r'^article/(?P<id>\d+)/$', views.article_detail)` | `id` به view ارسال می‌شود (خواناتر و امن‌تر) |
| `(?:...)` | Non-capturing group | `re_path(r'^(?:cat|dog)/$', views.pet_view)` | گروه فقط برای matching، به view ارسال نمی‌شود |
| `|` | **OR** | `re_path(r'^(cat|dog|bird)/$', views.pet_view)` | match یکی از cat/ یا dog/ یا bird/ |
| `(?=...)` | Positive Lookahead | `re_path(r'^user/(?=\w{3,10}/)', views.user_check)` | match فقط اگر 3–10 کاراکتر بعد از `/` باشد، capture نمی‌شود |
| `(?!...)` | Negative Lookahead | `re_path(r'^user/(?!admin/)\w+/$', views.user_check)` | match می‌شود مگر اینکه بعد از `/` admin باشد |
| `(?<=...)` | Positive Lookbehind | `re_path(r'^(?<=blog/)\d+/$', views.blog_year)` | فقط اعداد بعد از blog/ match می‌شوند |
| `(?<!...)` | Negative Lookbehind | `re_path(r'^(?<!private/)\d+/$', views.public_numbers)` | فقط اعدادی که قبلش private/ نیست match می‌شوند |
| `\b` | مرز کلمه | – | معمولاً در URL کاربرد ندارد، برای متن آزاد استفاده می‌شود |
| `\A` | شروع string | – | مشابه `^` |
| `\Z` | پایان string | – | مشابه `$` |
| `\s` | فاصله | – | معمولاً در URL استفاده نمی‌شود |
| `\S` | غیر فاصله | – | معمولاً در URL استفاده نمی‌شود |
| `\t \n \r` | tab, newline, carriage return | – | در URL کاربرد ندارد |
| `\` | escape character | `re_path(r'\.', views.dot_view)` | تطابق با نقطه واقعی (.) |

---

# 🔹 Complete Regex Table in `re_path` (English)

| Character / Pattern | Description | Example in `re_path` | Result / Usage |
|--------------------|------------|---------------------|----------------|
| `^` | Start of the string | `re_path(r'^blog/', views.blog_home)` | URL must start with `blog/` |
| `$` | End of the string | `re_path(r'^blog/$', views.blog_home)` | URL must exactly match `blog/` without extra path |
| `.` | Any character except `/` | `re_path(r'^user/.+/$', views.user_profile)` | Any URL after `user/` with at least one character |
| `*` | Zero or more occurrences | `re_path(r'^page.*$', views.page_view)` | page, page1, pageXYZ (zero or more characters after page) |
| `+` | One or more occurrences | `re_path(r'^item/.+/$', views.item_detail)` | item/1/, item/abc/ (at least one occurrence) |
| `?` | Zero or one occurrence | `re_path(r'^archive/?$', views.archive)` | archive or archive/ (optional `/`) |
| `{n}` | Exactly n occurrences | `re_path(r'^year/[0-9]{4}/$', views.year_archive)` | year/2025/ (exactly 4 digits) |
| `{n,m}` | Between n and m occurrences | `re_path(r'^code/[0-9]{2,5}/$', views.code_view)` | code/12/ to code/12345/ |
| `[]` | Character set | `re_path(r'^color/[rgb]/$', views.color_view)` | color/r/, color/g/, color/b/ |
| `[^]` | Negated set | `re_path(r'^item/[^0]/$', views.item_view)` | item/1/ but not item/0/ |
| `\d` | Digit | `re_path(r'^item/\d+/$', views.item_detail)` | item/123/ (any number of digits) |
| `\D` | Non-digit | `re_path(r'^item/\D+/$', views.item_text)` | item/abc/ (any number of non-digits) |
| `\w` | Letter, number, or `_` | `re_path(r'^user/\w+/$', views.user_profile)` | user/Alice_1/ |
| `\W` | Non-word character | `re_path(r'^special/\W+/$', views.special_view)` | special/!@#/ |
| `()` | Capturing group | `re_path(r'^article/(\d+)/$', views.article_detail)` | Article number is sent to the view |
| `(?P<name>...)` | Named capturing group | `re_path(r'^article/(?P<id>\d+)/$', views.article_detail)` | `id` is sent to the view (more readable and safer) |
| `(?:...)` | Non-capturing group | `re_path(r'^(?:cat|dog)/$', views.pet_view)` | Matching only, not sent to the view |
| `|` | OR | `re_path(r'^(cat|dog|bird)/$', views.pet_view)` | Matches cat/, dog/, or bird/ |
| `(?=...)` | Positive Lookahead | `re_path(r'^user/(?=\w{3,10}/)', views.user_check)` | Matches only if 3–10 characters follow `/`, not captured |
| `(?!...)` | Negative Lookahead | `re_path(r'^user/(?!admin/)\w+/$', views.user_check)` | Matches unless `admin/` follows `/` |
| `(?<=...)` | Positive Lookbehind | `re_path(r'^(?<=blog/)\d+/$', views.blog_year)` | Matches only digits after `blog/` |
| `(?<!...)` | Negative Lookbehind | `re_path(r'^(?<!private/)\d+/$', views.public_numbers)` | Matches only digits not preceded by `private/` |
| `\b` | Word boundary | – | Usually not used in URLs, mainly for free text |
| `\A` | Start of string | – | Same as `^` |
| `\Z` | End of string | – | Same as `$` |
| `\s` | Whitespace | – | Usually not used in URLs |
| `\S` | Non-whitespace | – | Usually not used in URLs |
| `\t \n \r` | Tab, newline, carriage return | – | Not used in URLs |
| `\` | Escape character | `re_path(r'\.', views.dot_view)` | Matches a literal dot (.) |
