Last updated: 2026-12-02

# مكتبة bandit للغة APL

فحص أمان الشيفرة. كلمات عربية للغة APL تلف حزمة Python الحقيقية `bandit`.

## التثبيت

```
عمار مكتبة تحميل bandit
```

أو من داخل مشروعك:

```apl
استورد bandit
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `bandit`، فلازم تكون متسطبة:

```
pip install bandit
```

## الكلمات اللي بتضيفها

**240 عنصراً عربياً** (الدوال: 194، الثوابت: 46).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `باندت_بلاكليستس_كالس_جين_بلاكليست` | `bandit.blacklists.calls.gen_blacklist` | دالة |
| `باندت_بلاكليستس_وتيلس_بويلد_كونف_قاموس` | `bandit.blacklists.utils.build_conf_dict` | دالة |
| `باندت_بلاكليستس_يمبورتس_جين_بلاكليست` | `bandit.blacklists.imports.gen_blacklist` | دالة |
| `باندت_بلوجينس_اب_ديبوج_فلاسك_ديبوج_صحيح` | `bandit.plugins.app_debug.flask_debug_true` | دالة |
| `باندت_بلوجينس_اسيرتس_اسيرت_وسيد` | `bandit.plugins.asserts.assert_used` | دالة |
| `باندت_بلوجينس_اسيرتس_جين_إعداد` | `bandit.plugins.asserts.gen_config` | دالة |
| `باندت_بلوجينس_بيتورتش_حمّل_بيتورتش_حمّل` | `bandit.plugins.pytorch_load.pytorch_load` | دالة |
| `باندت_بلوجينس_تارفيل_ونساف_ميمبيرس_تارفيل_ونساف_ميمبيرس` | `bandit.plugins.tarfile_unsafe_members.tarfile_unsafe_members` | دالة |
| `باندت_بلوجينس_تارفيل_ونساف_ميمبيرس_جلب_ميمبيرس_قيمة` | `bandit.plugins.tarfile_unsafe_members.get_members_value` | دالة |
| `باندت_بلوجينس_تارفيل_ونساف_ميمبيرس_يس_صفّي_بيانات` | `bandit.plugins.tarfile_unsafe_members.is_filter_data` | دالة |
| `باندت_بلوجينس_تارفيل_ونساف_ميمبيرس_يكسيك_يسوي` | `bandit.plugins.tarfile_unsafe_members.exec_issue` | دالة |
| `باندت_بلوجينس_تروجانساورك_تروجانساورك` | `bandit.plugins.trojansource.trojansource` | دالة |
| `باندت_بلوجينس_تري_يكسيبت_باس_تري_يكسيبت_باس` | `bandit.plugins.try_except_pass.try_except_pass` | دالة |
| `باندت_بلوجينس_تري_يكسيبت_باس_جين_إعداد` | `bandit.plugins.try_except_pass.gen_config` | دالة |
| `باندت_بلوجينس_تري_يكسيبت_كونتينوي_تري_يكسيبت_كونتينوي` | `bandit.plugins.try_except_continue.try_except_continue` | دالة |
| `باندت_بلوجينس_تري_يكسيبت_كونتينوي_جين_إعداد` | `bandit.plugins.try_except_continue.gen_config` | دالة |
| `باندت_بلوجينس_تسجيل_إعداد_ينسيكور_ليستين_تسجيل_إعداد_ينسيكور_ليستين` | `bandit.plugins.logging_config_insecure_listen.logging_config_insecure_listen` | دالة |
| `باندت_بلوجينس_جينجا_2_تيمبلاتيس_جينجا_2_اوتويسكاب_خطأ` | `bandit.plugins.jinja2_templates.jinja2_autoescape_false` | دالة |
| `باندت_بلوجينس_جينيرال_باد_ملف_بيرميسيونس_ضبط_باد_ملف_بيرميسيونس` | `bandit.plugins.general_bad_file_permissions.set_bad_file_permissions` | دالة |
| `باندت_بلوجينس_جينيرال_بيند_كل_ينتيرفاسيس_هاردكوديد_بيند_كل_ينتيرفاسيس` | `bandit.plugins.general_bind_all_interfaces.hardcoded_bind_all_interfaces` | دالة |
| `باندت_بلوجينس_جينيرال_هاردكوديد_باسورد_هاردكوديد_باسورد_افتراضي` | `bandit.plugins.general_hardcoded_password.hardcoded_password_default` | دالة |
| `باندت_بلوجينس_جينيرال_هاردكوديد_باسورد_هاردكوديد_باسورد_فونكارج` | `bandit.plugins.general_hardcoded_password.hardcoded_password_funcarg` | دالة |
| `باندت_بلوجينس_جينيرال_هاردكوديد_باسورد_هاردكوديد_باسورد_نص` | `bandit.plugins.general_hardcoded_password.hardcoded_password_string` | دالة |
| `باندت_بلوجينس_جينيرال_هاردكوديد_تمب_جين_إعداد` | `bandit.plugins.general_hardcoded_tmp.gen_config` | دالة |
| `باندت_بلوجينس_جينيرال_هاردكوديد_تمب_هاردكوديد_تمب_ديريكتوري` | `bandit.plugins.general_hardcoded_tmp.hardcoded_tmp_directory` | دالة |
| `باندت_بلوجينس_دجانجو_سقل_ينجيكتيون_دجانجو_راوسقل_وسيد` | `bandit.plugins.django_sql_injection.django_rawsql_used` | دالة |
| `باندت_بلوجينس_دجانجو_سقل_ينجيكتيون_دجانجو_يكسترا_وسيد` | `bandit.plugins.django_sql_injection.django_extra_used` | دالة |
| `باندت_بلوجينس_دجانجو_سقل_ينجيكتيون_كيوردس_2_قاموس` | `bandit.plugins.django_sql_injection.keywords2dict` | دالة |
| `باندت_بلوجينس_دجانجو_كس_ترانسفورم_2_استدعاء` | `bandit.plugins.django_xss.transform2call` | دالة |
| `باندت_بلوجينس_دجانجو_كس_تشيك_ريسك` | `bandit.plugins.django_xss.check_risk` | دالة |
| `باندت_بلوجينس_دجانجو_كس_دجانجو_مارك_ساف` | `bandit.plugins.django_xss.django_mark_safe` | دالة |
| `باندت_بلوجينس_دجانجو_كس_ديب_اسيجناتيون` | `bandit.plugins.django_xss.DeepAssignation` | دالة |
| `باندت_بلوجينس_دجانجو_كس_ديب_اسيجناتيون_يس_اسيجنيد` | `bandit.plugins.django_xss.DeepAssignation.is_assigned` | دالة |
| `باندت_بلوجينس_دجانجو_كس_ديب_اسيجناتيون_يس_اسيجنيد_ين` | `bandit.plugins.django_xss.DeepAssignation.is_assigned_in` | دالة |
| `باندت_بلوجينس_دجانجو_كس_يفالوات_استدعاء` | `bandit.plugins.django_xss.evaluate_call` | دالة |
| `باندت_بلوجينس_دجانجو_كس_يفالوات_فار` | `bandit.plugins.django_xss.evaluate_var` | دالة |
| `باندت_بلوجينس_ريكويست_ويثاوت_مهلة_ريكويست_ويثاوت_مهلة` | `bandit.plugins.request_without_timeout.request_without_timeout` | دالة |
| `باندت_بلوجينس_سش_نو_هوست_مفتاح_فيريفيكاتيون_سش_نو_هوست_مفتاح_فيريفيكاتيون` | `bandit.plugins.ssh_no_host_key_verification.ssh_no_host_key_verification` | دالة |
| `باندت_بلوجينس_سنمب_سيكوريتي_تشيك_سنمب_كريبتو_تشيك` | `bandit.plugins.snmp_security_check.snmp_crypto_check` | دالة |
| `باندت_بلوجينس_سنمب_سيكوريتي_تشيك_سنمب_ينسيكور_فيرسيون_تشيك` | `bandit.plugins.snmp_security_check.snmp_insecure_version_check` | دالة |
| `باندت_بلوجينس_ضعيف_كريبتوجرافيك_مفتاح_جين_إعداد` | `bandit.plugins.weak_cryptographic_key.gen_config` | دالة |
| `باندت_بلوجينس_ضعيف_كريبتوجرافيك_مفتاح_ضعيف_كريبتوجرافيك_مفتاح` | `bandit.plugins.weak_cryptographic_key.weak_cryptographic_key` | دالة |
| `باندت_بلوجينس_كريبتو_ريكويست_نو_سيرت_فاليداتيون_ريكويست_ويث_نو_سيرت_فاليداتيون` | `bandit.plugins.crypto_request_no_cert_validation.request_with_no_cert_validation` | دالة |
| `باندت_بلوجينس_ماركوبساف_ماركوب_كس_جين_إعداد` | `bandit.plugins.markupsafe_markup_xss.gen_config` | دالة |
| `باندت_بلوجينس_ماركوبساف_ماركوب_كس_ماركوبساف_ماركوب_كس` | `bandit.plugins.markupsafe_markup_xss.markupsafe_markup_xss` | دالة |
| `باندت_بلوجينس_ماكو_تيمبلاتيس_وس_من_ماكو_تيمبلاتيس` | `bandit.plugins.mako_templates.use_of_mako_templates` | دالة |
| `باندت_بلوجينس_هاشليب_ينسيكور_فونكتيونس_هاشليب` | `bandit.plugins.hashlib_insecure_functions.hashlib` | دالة |
| `باندت_بلوجينس_هوجينجفاك_ونساف_دونلود_هوجينجفاك_ونساف_دونلود` | `bandit.plugins.huggingface_unsafe_download.huggingface_unsafe_download` | دالة |
| `باندت_بلوجينس_يامل_حمّل_يامل_حمّل` | `bandit.plugins.yaml_load.yaml_load` | دالة |
| `باندت_بلوجينس_يكسيك_يكسيك_وسيد` | `bandit.plugins.exec.exec_used` | دالة |
| `باندت_بلوجينس_يكسيك_يكسيك_يسوي` | `bandit.plugins.exec.exec_issue` | دالة |
| `باندت_بلوجينس_ينجيكتيون_باراميكو_باراميكو_كالس` | `bandit.plugins.injection_paramiko.paramiko_calls` | دالة |
| `باندت_بلوجينس_ينجيكتيون_سقل_هاردكوديد_سقل_يكسبريسيونس` | `bandit.plugins.injection_sql.hardcoded_sql_expressions` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_أي_وثير_فونكتيون_ويث_شيل_يكوالس_صحيح` | `bandit.plugins.injection_shell.any_other_function_with_shell_equals_true` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_بدء_بروسيس_ويث_ا_شيل` | `bandit.plugins.injection_shell.start_process_with_a_shell` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_بدء_بروسيس_ويث_بارتيال_مسار` | `bandit.plugins.injection_shell.start_process_with_partial_path` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_بدء_بروسيس_ويث_نو_شيل` | `bandit.plugins.injection_shell.start_process_with_no_shell` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_جين_إعداد` | `bandit.plugins.injection_shell.gen_config` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_سوبروسيس_بوبين_ويث_شيل_يكوالس_صحيح` | `bandit.plugins.injection_shell.subprocess_popen_with_shell_equals_true` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_سوبروسيس_ويثاوت_شيل_يكوالس_صحيح` | `bandit.plugins.injection_shell.subprocess_without_shell_equals_true` | دالة |
| `باندت_بلوجينس_ينجيكتيون_شيل_يملك_شيل` | `bandit.plugins.injection_shell.has_shell` | دالة |
| `باندت_بلوجينس_ينجيكتيون_ويلدكارد_لينوكس_كوماندس_ويلدكارد_ينجيكتيون` | `bandit.plugins.injection_wildcard.linux_commands_wildcard_injection` | دالة |
| `باندت_بلوجينس_ينسيكور_سل_تلس_جلب_باد_بروتو_فيرسيونس` | `bandit.plugins.insecure_ssl_tls.get_bad_proto_versions` | دالة |
| `باندت_بلوجينس_ينسيكور_سل_تلس_جين_إعداد` | `bandit.plugins.insecure_ssl_tls.gen_config` | دالة |
| `باندت_بلوجينس_ينسيكور_سل_تلس_سل_ويث_باد_ديفاولتس` | `bandit.plugins.insecure_ssl_tls.ssl_with_bad_defaults` | دالة |
| `باندت_بلوجينس_ينسيكور_سل_تلس_سل_ويث_باد_فيرسيون` | `bandit.plugins.insecure_ssl_tls.ssl_with_bad_version` | دالة |
| `باندت_بلوجينس_ينسيكور_سل_تلس_سل_ويث_نو_فيرسيون` | `bandit.plugins.insecure_ssl_tls.ssl_with_no_version` | دالة |
| `باندت_فورماتيرس_جسون_ريبورت` | `bandit.formatters.json.report` | دالة |
| `باندت_فورماتيرس_سكرين_جلب_ريسولتس` | `bandit.formatters.screen.get_results` | دالة |
| `باندت_فورماتيرس_سكرين_جلب_فيربوس_ديتيلس` | `bandit.formatters.screen.get_verbose_details` | دالة |
| `باندت_فورماتيرس_سكرين_جلب_ميتريكس` | `bandit.formatters.screen.get_metrics` | دالة |
| `باندت_فورماتيرس_سكرين_دو_برينت` | `bandit.formatters.screen.do_print` | دالة |
| `باندت_فورماتيرس_سكرين_ريبورت` | `bandit.formatters.screen.report` | دالة |
| `باندت_فورماتيرس_سكرين_هيدير` | `bandit.formatters.screen.header` | دالة |
| `باندت_فورماتيرس_كسف_ريبورت` | `bandit.formatters.csv.report` | دالة |
| `باندت_فورماتيرس_كسمل_ريبورت` | `bandit.formatters.xml.report` | دالة |
| `باندت_فورماتيرس_كوستوم_ريبورت` | `bandit.formatters.custom.report` | دالة |
| `باندت_فورماتيرس_كوستوم_ساف_مابير` | `bandit.formatters.custom.SafeMapper` | دالة |
| `باندت_فورماتيرس_نص_جلب_ريسولتس` | `bandit.formatters.text.get_results` | دالة |
| `باندت_فورماتيرس_نص_جلب_فيربوس_ديتيلس` | `bandit.formatters.text.get_verbose_details` | دالة |
| `باندت_فورماتيرس_نص_جلب_ميتريكس` | `bandit.formatters.text.get_metrics` | دالة |
| `باندت_فورماتيرس_نص_ريبورت` | `bandit.formatters.text.report` | دالة |
| `باندت_فورماتيرس_هتمل_ريبورت` | `bandit.formatters.html.report` | دالة |
| `باندت_فورماتيرس_وتيلس_وراب_ملف_وبجيكت` | `bandit.formatters.utils.wrap_file_object` | دالة |
| `باندت_فورماتيرس_يامل_ريبورت` | `bandit.formatters.yaml.report` | دالة |
| `باندت_كلي_إعداد_جينيراتور_بارس_ارجس` | `bandit.cli.config_generator.parse_args` | دالة |
| `باندت_كلي_إعداد_جينيراتور_جلب_إعداد_سيتينجس` | `bandit.cli.config_generator.get_config_settings` | دالة |
| `باندت_كلي_إعداد_جينيراتور_مين` | `bandit.cli.config_generator.main` | دالة |
| `باندت_كلي_إعداد_جينيراتور_ينيت_لوجير` | `bandit.cli.config_generator.init_logger` | دالة |
| `باندت_كلي_باسيلين_باسيلين_سيتوب` | `bandit.cli.baseline.baseline_setup` | دالة |
| `باندت_كلي_باسيلين_مين` | `bandit.cli.baseline.main` | دالة |
| `باندت_كلي_باسيلين_ينيت_لوجير` | `bandit.cli.baseline.init_logger` | دالة |
| `باندت_كلي_باسيلين_ينيتياليز` | `bandit.cli.baseline.initialize` | دالة |
| `باندت_كلي_مين_مين` | `bandit.cli.main.main` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد` | `bandit.core.config.BanditConfig` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد_جلب_خيار` | `bandit.core.config.BanditConfig.get_option` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد_جلب_سيتينج` | `bandit.core.config.BanditConfig.get_setting` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد_فاليدات` | `bandit.core.config.BanditConfig.validate` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد_كونفيرت_ليجاسي_إعداد` | `bandit.core.config.BanditConfig.convert_legacy_config` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد_كونفيرت_ليجاسي_بلاكليست_بيانات` | `bandit.core.config.BanditConfig.convert_legacy_blacklist_data` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد_كونفيرت_ليجاسي_بلاكليست_تيستس` | `bandit.core.config.BanditConfig.convert_legacy_blacklist_tests` | دالة |
| `باندت_كور_إعداد_بانديت_إعداد_كونفيرت_ناميس_إلى_يدس` | `bandit.core.config.BanditConfig.convert_names_to_ids` | دالة |
| `باندت_كور_بلاكليستينج_بلاكليست` | `bandit.core.blacklisting.blacklist` | دالة |
| `باندت_كور_بلاكليستينج_ريبورت_يسوي` | `bandit.core.blacklisting.report_issue` | دالة |
| `باندت_كور_تيست_بروبيرتيس_اكسيبتس_باسيلين` | `bandit.core.test_properties.accepts_baseline` | دالة |
| `باندت_كور_تيست_بروبيرتيس_تاكيس_إعداد` | `bandit.core.test_properties.takes_config` | دالة |
| `باندت_كور_تيست_بروبيرتيس_تشيكس` | `bandit.core.test_properties.checks` | دالة |
| `باندت_كور_تيست_بروبيرتيس_تيست_يد` | `bandit.core.test_properties.test_id` | دالة |
| `باندت_كور_تيست_ضبط_بانديت_تيست_ضبط` | `bandit.core.test_set.BanditTestSet` | دالة |
| `باندت_كور_تيست_ضبط_بانديت_تيست_ضبط_جلب_تيستس` | `bandit.core.test_set.BanditTestSet.get_tests` | دالة |
| `باندت_كور_تيستير_بانديت_تيستير` | `bandit.core.tester.BanditTester` | دالة |
| `باندت_كور_تيستير_بانديت_تيستير_ريبورت_خطأ` | `bandit.core.tester.BanditTester.report_error` | دالة |
| `باندت_كور_تيستير_بانديت_تيستير_شغّل_تيستس` | `bandit.core.tester.BanditTester.run_tests` | دالة |
| `باندت_كور_دوكس_وتيلس_جلب_ورل` | `bandit.core.docs_utils.get_url` | دالة |
| `باندت_كور_كونتيكست_كونتيكست` | `bandit.core.context.Context` | دالة |
| `باندت_كور_كونتيكست_كونتيكست_تشيك_استدعاء_ارج_قيمة` | `bandit.core.context.Context.check_call_arg_value` | دالة |
| `باندت_كور_كونتيكست_كونتيكست_جلب_استدعاء_ارج_عند_بوسيتيون` | `bandit.core.context.Context.get_call_arg_at_position` | دالة |
| `باندت_كور_كونتيكست_كونتيكست_جلب_استدعاء_ارج_قيمة` | `bandit.core.context.Context.get_call_arg_value` | دالة |
| `باندت_كور_كونتيكست_كونتيكست_جلب_لينينو_فور_استدعاء_ارج` | `bandit.core.context.Context.get_lineno_for_call_arg` | دالة |
| `باندت_كور_كونتيكست_كونتيكست_يس_مودول_بينج_يمبورتيد` | `bandit.core.context.Context.is_module_being_imported` | دالة |
| `باندت_كور_كونتيكست_كونتيكست_يس_مودول_يمبورتيد_ليك` | `bandit.core.context.Context.is_module_imported_like` | دالة |
| `باندت_كور_كونتيكست_كونتيكست_يس_مودول_يمبورتيد_يكساكت` | `bandit.core.context.Context.is_module_imported_exact` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير` | `bandit.core.manager.BanditManager` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_اوتبوت_ريسولتس` | `bandit.core.manager.BanditManager.output_results` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_بوبولات_باسيلين` | `bandit.core.manager.BanditManager.populate_baseline` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_جلب_سكيبيد` | `bandit.core.manager.BanditManager.get_skipped` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_جلب_يسوي_قائمة` | `bandit.core.manager.BanditManager.get_issue_list` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_ديسكوفير_فيليس` | `bandit.core.manager.BanditManager.discover_files` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_ريسولتس_عدد` | `bandit.core.manager.BanditManager.results_count` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_شغّل_تيستس` | `bandit.core.manager.BanditManager.run_tests` | دالة |
| `باندت_كور_ماناجير_بانديت_ماناجير_صفّي_ريسولتس` | `bandit.core.manager.BanditManager.filter_results` | دالة |
| `باندت_كور_ميتا_است_بانديت_ميتا_است` | `bandit.core.meta_ast.BanditMetaAst` | دالة |
| `باندت_كور_ميتا_است_بانديت_ميتا_است_أضف_نود` | `bandit.core.meta_ast.BanditMetaAst.add_node` | دالة |
| `باندت_كور_ميتريكس_ميتريكس` | `bandit.core.metrics.Metrics` | دالة |
| `باندت_كور_ميتريكس_ميتريكس_اجريجات` | `bandit.core.metrics.Metrics.aggregate` | دالة |
| `باندت_كور_ميتريكس_ميتريكس_بداية` | `bandit.core.metrics.Metrics.begin` | دالة |
| `باندت_كور_ميتريكس_ميتريكس_عدد_لوكس` | `bandit.core.metrics.Metrics.count_locs` | دالة |
| `باندت_كور_ميتريكس_ميتريكس_عدد_يسويس` | `bandit.core.metrics.Metrics.count_issues` | دالة |
| `باندت_كور_ميتريكس_ميتريكس_نوت_سكيبيد_تيست` | `bandit.core.metrics.Metrics.note_skipped_test` | دالة |
| `باندت_كور_ميتريكس_ميتريكس_نوت_نوسيك` | `bandit.core.metrics.Metrics.note_nosec` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور` | `bandit.core.node_visitor.BanditNodeVisitor` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_بر_فيسيت` | `bandit.core.node_visitor.BanditNodeVisitor.pre_visit` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_بروسيس` | `bandit.core.node_visitor.BanditNodeVisitor.process` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_بوست_فيسيت` | `bandit.core.node_visitor.BanditNodeVisitor.post_visit` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_جينيريك_فيسيت` | `bandit.core.node_visitor.BanditNodeVisitor.generic_visit` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_حدّث_سكوريس` | `bandit.core.node_visitor.BanditNodeVisitor.update_scores` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت` | `bandit.core.node_visitor.BanditNodeVisitor.visit` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_استدعاء` | `bandit.core.node_visitor.BanditNodeVisitor.visit_Call` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_بايتات` | `bandit.core.node_visitor.BanditNodeVisitor.visit_Bytes` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_فونكتيون_ديف` | `bandit.core.node_visitor.BanditNodeVisitor.visit_FunctionDef` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_كلاس_ديف` | `bandit.core.node_visitor.BanditNodeVisitor.visit_ClassDef` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_كونستانت` | `bandit.core.node_visitor.BanditNodeVisitor.visit_Constant` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_نص` | `bandit.core.node_visitor.BanditNodeVisitor.visit_Str` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_يمبورت` | `bandit.core.node_visitor.BanditNodeVisitor.visit_Import` | دالة |
| `باندت_كور_نود_فيسيتور_بانديت_نود_فيسيتور_فيسيت_يمبورت_فروم` | `bandit.core.node_visitor.BanditNodeVisitor.visit_ImportFrom` | دالة |
| `باندت_كور_وتيلس_إعداد_خطأ` | `bandit.core.utils.ConfigError` | دالة |
| `باندت_كور_وتيلس_بارس_يني_ملف` | `bandit.core.utils.parse_ini_file` | دالة |
| `باندت_كور_وتيلس_بروفيل_نوت_فاوند` | `bandit.core.utils.ProfileNotFound` | دالة |
| `باندت_كور_وتيلس_تشيك_است_نود` | `bandit.core.utils.check_ast_node` | دالة |
| `باندت_كور_وتيلس_جلب_استدعاء_اسم` | `bandit.core.utils.get_call_name` | دالة |
| `باندت_كور_وتيلس_جلب_فونك_اسم` | `bandit.core.utils.get_func_name` | دالة |
| `باندت_كور_وتيلس_جلب_كاليد_اسم` | `bandit.core.utils.get_called_name` | دالة |
| `باندت_كور_وتيلس_جلب_كوال_اتر` | `bandit.core.utils.get_qual_attr` | دالة |
| `باندت_كور_وتيلس_جلب_مسار_فور_فونكتيون` | `bandit.core.utils.get_path_for_function` | دالة |
| `باندت_كور_وتيلس_جلب_مودول_كوالنام_فروم_مسار` | `bandit.core.utils.get_module_qualname_from_path` | دالة |
| `باندت_كور_وتيلس_جلب_نوسيك` | `bandit.core.utils.get_nosec` | دالة |
| `باندت_كور_وتيلس_ديبجيتاتر` | `bandit.core.utils.deepgetattr` | دالة |
| `باندت_كور_وتيلس_كالك_لينيرانج` | `bandit.core.utils.calc_linerange` | دالة |
| `باندت_كور_وتيلس_كونكات_نص` | `bandit.core.utils.concat_string` | دالة |
| `باندت_كور_وتيلس_لينيرانج` | `bandit.core.utils.linerange` | دالة |
| `باندت_كور_وتيلس_ناميسباك_مسار_اربط` | `bandit.core.utils.namespace_path_join` | دالة |
| `باندت_كور_وتيلس_ناميسباك_مسار_قسّم` | `bandit.core.utils.namespace_path_split` | دالة |
| `باندت_كور_وتيلس_وارنينجس_فورماتير` | `bandit.core.utils.warnings_formatter` | دالة |
| `باندت_كور_وتيلس_يسكابيد_بايتات_ريبريسينتاتيون` | `bandit.core.utils.escaped_bytes_representation` | دالة |
| `باندت_كور_وتيلس_ينفاليد_مودول_مسار` | `bandit.core.utils.InvalidModulePath` | دالة |
| `باندت_كور_يسوي_كو` | `bandit.core.issue.Cwe` | دالة |
| `باندت_كور_يسوي_كو_اس_جسونس` | `bandit.core.issue.Cwe.as_jsons` | دالة |
| `باندت_كور_يسوي_كو_اس_قاموس` | `bandit.core.issue.Cwe.as_dict` | دالة |
| `باندت_كور_يسوي_كو_فروم_قاموس` | `bandit.core.issue.Cwe.from_dict` | دالة |
| `باندت_كور_يسوي_كو_فروم_قاموس_2` | `bandit.core.issue.cwe_from_dict` | دالة |
| `باندت_كور_يسوي_كو_لينك` | `bandit.core.issue.Cwe.link` | دالة |
| `باندت_كور_يسوي_يسوي` | `bandit.core.issue.Issue` | دالة |
| `باندت_كور_يسوي_يسوي_اس_قاموس` | `bandit.core.issue.Issue.as_dict` | دالة |
| `باندت_كور_يسوي_يسوي_جلب_كود` | `bandit.core.issue.Issue.get_code` | دالة |
| `باندت_كور_يسوي_يسوي_صفّي` | `bandit.core.issue.Issue.filter` | دالة |
| `باندت_كور_يسوي_يسوي_فروم_قاموس` | `bandit.core.issue.Issue.from_dict` | دالة |
| `باندت_كور_يسوي_يسوي_فروم_قاموس_2` | `bandit.core.issue.issue_from_dict` | دالة |
| `باندت_كور_يكستينسيون_لودير_ماناجير` | `bandit.core.extension_loader.Manager` | دالة |
| `باندت_كور_يكستينسيون_لودير_ماناجير_تشيك_يد` | `bandit.core.extension_loader.Manager.check_id` | دالة |
| `باندت_كور_يكستينسيون_لودير_ماناجير_جلب_تيست_يد` | `bandit.core.extension_loader.Manager.get_test_id` | دالة |
| `باندت_كور_يكستينسيون_لودير_ماناجير_حمّل_بلاكليستس` | `bandit.core.extension_loader.Manager.load_blacklists` | دالة |
| `باندت_كور_يكستينسيون_لودير_ماناجير_حمّل_بلوجينس` | `bandit.core.extension_loader.Manager.load_plugins` | دالة |
| `باندت_كور_يكستينسيون_لودير_ماناجير_حمّل_فورماتيرس` | `bandit.core.extension_loader.Manager.load_formatters` | دالة |
| `باندت_كور_يكستينسيون_لودير_ماناجير_فاليدات_بروفيل` | `bandit.core.extension_loader.Manager.validate_profile` | دالة |
| `باندت_HIGH` | `bandit.HIGH` | ثابت |
| `باندت_LOW` | `bandit.LOW` | ثابت |
| `باندت_بلوجينس_جينيرال_هاردكوديد_باسورد_RE_WORDS` | `bandit.plugins.general_hardcoded_password.RE_WORDS` | ثابت |
| `باندت_فورماتيرس_سكرين_IS_WIN_بلاتفورم` | `bandit.formatters.screen.IS_WIN_PLATFORM` | ثابت |
| `باندت_فورماتيرس_سكرين_كولوراما` | `bandit.formatters.screen.COLORAMA` | ثابت |
| `باندت_كلي_إعداد_جينيراتور_PROG_NAME` | `bandit.cli.config_generator.PROG_NAME` | ثابت |
| `باندت_كلي_مين_BASE_إعداد` | `bandit.cli.main.BASE_CONFIG` | ثابت |
| `باندت_كور_HIGH` | `bandit.core.HIGH` | ثابت |
| `باندت_كور_LOW` | `bandit.core.LOW` | ثابت |
| `باندت_كور_كونستانتس_HIGH` | `bandit.core.constants.HIGH` | ثابت |
| `باندت_كور_كونستانتس_LOW` | `bandit.core.constants.LOW` | ثابت |
| `باندت_كور_كونستانتس_كونفيدينك_افتراضي` | `bandit.core.constants.CONFIDENCE_DEFAULT` | ثابت |
| `باندت_كور_كونستانتس_ميديوم` | `bandit.core.constants.MEDIUM` | ثابت |
| `باندت_كور_كونستانتس_ونديفينيد` | `bandit.core.constants.UNDEFINED` | ثابت |
| `باندت_كور_كونفيدينك_افتراضي` | `bandit.core.CONFIDENCE_DEFAULT` | ثابت |
| `باندت_كور_ماناجير_بروجريس_ثريشولد` | `bandit.core.manager.PROGRESS_THRESHOLD` | ثابت |
| `باندت_كور_ميديوم` | `bandit.core.MEDIUM` | ثابت |
| `باندت_كور_ونديفينيد` | `bandit.core.UNDEFINED` | ثابت |
| `باندت_كور_يسوي_كو_BASIC_XSS` | `bandit.core.issue.Cwe.BASIC_XSS` | ثابت |
| `باندت_كور_يسوي_كو_CODE_ينجيكتيون` | `bandit.core.issue.Cwe.CODE_INJECTION` | ثابت |
| `باندت_كور_يسوي_كو_HARD_CODED_باسورد` | `bandit.core.issue.Cwe.HARD_CODED_PASSWORD` | ثابت |
| `باندت_كور_يسوي_كو_MITRE_URL_باتيرن` | `bandit.core.issue.Cwe.MITRE_URL_PATTERN` | ثابت |
| `باندت_كور_يسوي_كو_OS_كوماند_ينجيكتيون` | `bandit.core.issue.Cwe.OS_COMMAND_INJECTION` | ثابت |
| `باندت_كور_يسوي_كو_PATH_ترافيرسال` | `bandit.core.issue.Cwe.PATH_TRAVERSAL` | ثابت |
| `باندت_كور_يسوي_كو_SQL_ينجيكتيون` | `bandit.core.issue.Cwe.SQL_INJECTION` | ثابت |
| `باندت_كور_يسوي_كو_XSS` | `bandit.core.issue.Cwe.XSS` | ثابت |
| `باندت_كور_يسوي_كو_بروكين_كريبتو` | `bandit.core.issue.Cwe.BROKEN_CRYPTO` | ثابت |
| `باندت_كور_يسوي_كو_دونلود_OF_CODE_ويثاوت_ينتيجريتي_CHECK` | `bandit.core.issue.Cwe.DOWNLOAD_OF_CODE_WITHOUT_INTEGRITY_CHECK` | ثابت |
| `باندت_كور_يسوي_كو_ديسيرياليزاتيون_OF_ونتروستيد_DATA` | `bandit.core.issue.Cwe.DESERIALIZATION_OF_UNTRUSTED_DATA` | ثابت |
| `باندت_كور_يسوي_كو_كليرتيكست_ترانسميسيون` | `bandit.core.issue.Cwe.CLEARTEXT_TRANSMISSION` | ثابت |
| `باندت_كور_يسوي_كو_مولتيبل_BINDS` | `bandit.core.issue.Cwe.MULTIPLE_BINDS` | ثابت |
| `باندت_كور_يسوي_كو_نوتسيت` | `bandit.core.issue.Cwe.NOTSET` | ثابت |
| `باندت_كور_يسوي_كو_ونكونتروليد_ريساورك_كونسومبتيون` | `bandit.core.issue.Cwe.UNCONTROLLED_RESOURCE_CONSUMPTION` | ثابت |
| `باندت_كور_يسوي_كو_يمبروبير_CERT_فاليداتيون` | `bandit.core.issue.Cwe.IMPROPER_CERT_VALIDATION` | ثابت |
| `باندت_كور_يسوي_كو_يمبروبير_CHECK_OF_يكسيبت_COND` | `bandit.core.issue.Cwe.IMPROPER_CHECK_OF_EXCEPT_COND` | ثابت |
| `باندت_كور_يسوي_كو_يمبروبير_INPUT_فاليداتيون` | `bandit.core.issue.Cwe.IMPROPER_INPUT_VALIDATION` | ثابت |
| `باندت_كور_يسوي_كو_يمبروبير_اكسيس_كونترول` | `bandit.core.issue.Cwe.IMPROPER_ACCESS_CONTROL` | ثابت |
| `باندت_كور_يسوي_كو_يمبروبير_ويلدكارد_نيوتراليزاتيون` | `bandit.core.issue.Cwe.IMPROPER_WILDCARD_NEUTRALIZATION` | ثابت |
| `باندت_كور_يسوي_كو_ينابروبريات_ينكودينج_FOR_اوتبوت_كونتيكست` | `bandit.core.issue.Cwe.INAPPROPRIATE_ENCODING_FOR_OUTPUT_CONTEXT` | ثابت |
| `باندت_كور_يسوي_كو_يناديكوات_ينكريبتيون_سترينجث` | `bandit.core.issue.Cwe.INADEQUATE_ENCRYPTION_STRENGTH` | ثابت |
| `باندت_كور_يسوي_كو_ينسوفيسينت_عشوائي_قيم` | `bandit.core.issue.Cwe.INSUFFICIENT_RANDOM_VALUES` | ثابت |
| `باندت_كور_يسوي_كو_ينسيكور_TEMP_FILE` | `bandit.core.issue.Cwe.INSECURE_TEMP_FILE` | ثابت |
| `باندت_كور_يسوي_كو_ينكوريكت_بيرميسيون_اسيجنمينت` | `bandit.core.issue.Cwe.INCORRECT_PERMISSION_ASSIGNMENT` | ثابت |
| `باندت_كونفيدينك_افتراضي` | `bandit.CONFIDENCE_DEFAULT` | ثابت |
| `باندت_ميديوم` | `bandit.MEDIUM` | ثابت |
| `باندت_ونديفينيد` | `bandit.UNDEFINED` | ثابت |
