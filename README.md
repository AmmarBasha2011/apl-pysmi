Last updated: 2026-12-04

# مكتبة pysmi للغة APL

مكتبة pysmi للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `pysmi`.

## التثبيت

```
عمار مكتبة تحميل pysmi
```

أو من داخل مشروعك:

```apl
استورد pysmi
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `pysmi`، فلازم تكون متسطبة:

```
pip install pysmi
```

## الكلمات اللي بتضيفها

**236 عنصراً عربياً** (الدوال: 216، الثوابت: 20).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `بيسمي_بارسير_أساس_مجرد_بارسير` | `pysmi.parser.base.AbstractParser` | دالة |
| `بيسمي_بارسير_أساس_مجرد_بارسير_بارس` | `pysmi.parser.base.AbstractParser.parse` | دالة |
| `بيسمي_بارسير_أساس_مجرد_بارسير_ريسيت` | `pysmi.parser.base.AbstractParser.reset` | دالة |
| `بيسمي_بارسير_سمي_بارسير_فاكتوري` | `pysmi.parser.smi.parserFactory` | دالة |
| `بيسمي_بارسير_لارك_بارسير_بارسير_فاكتوري` | `pysmi.parser.lark_parser.parserFactory` | دالة |
| `بيسمي_بارسير_لارك_بارسير_سمي_V_2_بارسير` | `pysmi.parser.lark_parser.SmiV2Parser` | دالة |
| `بيسمي_بارسير_لارك_بارسير_سمي_V_2_بارسير_بارس` | `pysmi.parser.lark_parser.SmiV2Parser.parse` | دالة |
| `بيسمي_بارسير_لارك_بارسير_سمي_V_2_بارسير_ريسيت` | `pysmi.parser.lark_parser.SmiV2Parser.reset` | دالة |
| `بيسمي_بارسير_نول_نول_بارسير` | `pysmi.parser.null.NullParser` | دالة |
| `بيسمي_بارسير_نول_نول_بارسير_بارس` | `pysmi.parser.null.NullParser.parse` | دالة |
| `بيسمي_بارسير_نول_نول_بارسير_ريسيت` | `pysmi.parser.null.NullParser.reset` | دالة |
| `بيسمي_بوروير_أساس_مجرد_بوروير` | `pysmi.borrower.base.AbstractBorrower` | دالة |
| `بيسمي_بوروير_أساس_مجرد_بوروير_جلب_بيانات` | `pysmi.borrower.base.AbstractBorrower.get_data` | دالة |
| `بيسمي_بوروير_أساس_مجرد_بوروير_ضبط_خيارات` | `pysmi.borrower.base.AbstractBorrower.set_options` | دالة |
| `بيسمي_بوروير_انيفيل_أي_ملف_بوروير` | `pysmi.borrower.anyfile.AnyFileBorrower` | دالة |
| `بيسمي_بوروير_بيفيل_بي_ملف_بوروير` | `pysmi.borrower.pyfile.PyFileBorrower` | دالة |
| `بيسمي_خطأ_بي_سمي_بارسير_خطأ` | `pysmi.error.PySmiParserError` | دالة |
| `بيسمي_خطأ_بي_سمي_خطأ` | `pysmi.error.PySmiError` | دالة |
| `بيسمي_خطأ_بي_سمي_ريدير_خطأ` | `pysmi.error.PySmiReaderError` | دالة |
| `بيسمي_خطأ_بي_سمي_ريدير_ملف_نوت_فاوند_خطأ` | `pysmi.error.PySmiReaderFileNotFoundError` | دالة |
| `بيسمي_خطأ_بي_سمي_ريدير_ملف_نوت_موديفيد_خطأ` | `pysmi.error.PySmiReaderFileNotModifiedError` | دالة |
| `بيسمي_خطأ_بي_سمي_سيرتشير_خطأ` | `pysmi.error.PySmiSearcherError` | دالة |
| `بيسمي_خطأ_بي_سمي_سيمانتيك_خطأ` | `pysmi.error.PySmiSemanticError` | دالة |
| `بيسمي_خطأ_بي_سمي_سينتاكس_خطأ` | `pysmi.error.PySmiSyntaxError` | دالة |
| `بيسمي_خطأ_بي_سمي_كوديجين_خطأ` | `pysmi.error.PySmiCodegenError` | دالة |
| `بيسمي_خطأ_بي_سمي_ليكسير_خطأ` | `pysmi.error.PySmiLexerError` | دالة |
| `بيسمي_خطأ_بي_سمي_ملف_نوت_فاوند_خطأ` | `pysmi.error.PySmiFileNotFoundError` | دالة |
| `بيسمي_خطأ_بي_سمي_ملف_نوت_موديفيد_خطأ` | `pysmi.error.PySmiFileNotModifiedError` | دالة |
| `بيسمي_خطأ_بي_سمي_وريتير_خطأ` | `pysmi.error.PySmiWriterError` | دالة |
| `بيسمي_ديبوج_برينتير` | `pysmi.debug.Printer` | دالة |
| `بيسمي_ديبوج_برينتير_جلب_كورينت_لوجير` | `pysmi.debug.Printer.get_current_logger` | دالة |
| `بيسمي_ديبوج_ديبوج` | `pysmi.debug.Debug` | دالة |
| `بيسمي_ديبوج_ديبوج_جلب_كورينت_برينتير` | `pysmi.debug.Debug.get_current_printer` | دالة |
| `بيسمي_ديبوج_ديبوج_جلب_كورينت_لوجير` | `pysmi.debug.Debug.get_current_logger` | دالة |
| `بيسمي_ديبوج_ضبط_لوجير` | `pysmi.debug.set_logger` | دالة |
| `بيسمي_ريدير_أساس_مجرد_ريدير` | `pysmi.reader.base.AbstractReader` | دالة |
| `بيسمي_ريدير_أساس_مجرد_ريدير_جلب_بيانات` | `pysmi.reader.base.AbstractReader.get_data` | دالة |
| `بيسمي_ريدير_أساس_مجرد_ريدير_جلب_ميب_فاريانتس` | `pysmi.reader.base.AbstractReader.get_mib_variants` | دالة |
| `بيسمي_ريدير_أساس_مجرد_ريدير_ضبط_خيارات` | `pysmi.reader.base.AbstractReader.set_options` | دالة |
| `بيسمي_ريدير_رد_نداء_رد_نداء_ريدير` | `pysmi.reader.callback.CallbackReader` | دالة |
| `بيسمي_ريدير_رد_نداء_رد_نداء_ريدير_جلب_بيانات` | `pysmi.reader.callback.CallbackReader.get_data` | دالة |
| `بيسمي_ريدير_زيبريدير_اضمم_ريدير` | `pysmi.reader.zipreader.ZipReader` | دالة |
| `بيسمي_ريدير_زيبريدير_اضمم_ريدير_جلب_بيانات` | `pysmi.reader.zipreader.ZipReader.get_data` | دالة |
| `بيسمي_ريدير_زيبريدير_ملف_ليك` | `pysmi.reader.zipreader.FileLike` | دالة |
| `بيسمي_ريدير_زيبريدير_ملف_ليك_أغلق` | `pysmi.reader.zipreader.FileLike.close` | دالة |
| `بيسمي_ريدير_زيبريدير_ملف_ليك_ابحث` | `pysmi.reader.zipreader.FileLike.seek` | دالة |
| `بيسمي_ريدير_زيبريدير_ملف_ليك_اقرأ` | `pysmi.reader.zipreader.FileLike.read` | دالة |
| `بيسمي_ريدير_زيبريدير_ملف_ليك_تيل` | `pysmi.reader.zipreader.FileLike.tell` | دالة |
| `بيسمي_ريدير_لوكالفيل_ملف_ريدير` | `pysmi.reader.localfile.FileReader` | دالة |
| `بيسمي_ريدير_لوكالفيل_ملف_ريدير_جلب_بيانات` | `pysmi.reader.localfile.FileReader.get_data` | دالة |
| `بيسمي_ريدير_لوكالفيل_ملف_ريدير_جلب_سوبديرس` | `pysmi.reader.localfile.FileReader.get_subdirs` | دالة |
| `بيسمي_ريدير_لوكالفيل_ملف_ريدير_جلب_ميب_فاريانتس` | `pysmi.reader.localfile.FileReader.get_mib_variants` | دالة |
| `بيسمي_ريدير_لوكالفيل_ملف_ريدير_حمّل_فهرس` | `pysmi.reader.localfile.FileReader.load_index` | دالة |
| `بيسمي_ريدير_هتبكلينت_هتب_ريدير` | `pysmi.reader.httpclient.HttpReader` | دالة |
| `بيسمي_ريدير_هتبكلينت_هتب_ريدير_جلب_بيانات` | `pysmi.reader.httpclient.HttpReader.get_data` | دالة |
| `بيسمي_ريدير_ورل_جلب_ريديرس_فروم_ورلس` | `pysmi.reader.url.get_readers_from_urls` | دالة |
| `بيسمي_سيرتشير_أساس_مجرد_سيرتشير` | `pysmi.searcher.base.AbstractSearcher` | دالة |
| `بيسمي_سيرتشير_أساس_مجرد_سيرتشير_ضبط_خيارات` | `pysmi.searcher.base.AbstractSearcher.set_options` | دالة |
| `بيسمي_سيرتشير_أساس_مجرد_سيرتشير_ملف_يكسيستس` | `pysmi.searcher.base.AbstractSearcher.file_exists` | دالة |
| `بيسمي_سيرتشير_انيفيل_أي_ملف_سيرتشير` | `pysmi.searcher.anyfile.AnyFileSearcher` | دالة |
| `بيسمي_سيرتشير_انيفيل_أي_ملف_سيرتشير_ملف_يكسيستس` | `pysmi.searcher.anyfile.AnyFileSearcher.file_exists` | دالة |
| `بيسمي_سيرتشير_بيباكاج_بي_باكاج_سيرتشير` | `pysmi.searcher.pypackage.PyPackageSearcher` | دالة |
| `بيسمي_سيرتشير_بيباكاج_بي_باكاج_سيرتشير_ملف_يكسيستس` | `pysmi.searcher.pypackage.PyPackageSearcher.file_exists` | دالة |
| `بيسمي_سيرتشير_بيفيل_بي_ملف_سيرتشير` | `pysmi.searcher.pyfile.PyFileSearcher` | دالة |
| `بيسمي_سيرتشير_بيفيل_بي_ملف_سيرتشير_ملف_يكسيستس` | `pysmi.searcher.pyfile.PyFileSearcher.file_exists` | دالة |
| `بيسمي_سيرتشير_ستوب_ستوب_سيرتشير` | `pysmi.searcher.stub.StubSearcher` | دالة |
| `بيسمي_سيرتشير_ستوب_ستوب_سيرتشير_ملف_يكسيستس` | `pysmi.searcher.stub.StubSearcher.file_exists` | دالة |
| `بيسمي_كوديجين_أساس_حدّث_قاموس` | `pysmi.codegen.base.update_dict` | دالة |
| `بيسمي_كوديجين_أساس_دوريبر` | `pysmi.codegen.base.dorepr` | دالة |
| `بيسمي_كوديجين_أساس_مجرد_كود_جين` | `pysmi.codegen.base.AbstractCodeGen` | دالة |
| `بيسمي_كوديجين_أساس_مجرد_كود_جين_ترانس_وبيرس` | `pysmi.codegen.base.AbstractCodeGen.trans_opers` | دالة |
| `بيسمي_كوديجين_أساس_مجرد_كود_جين_جين_فهرس` | `pysmi.codegen.base.AbstractCodeGen.gen_index` | دالة |
| `بيسمي_كوديجين_أساس_مجرد_كود_جين_جين_كود` | `pysmi.codegen.base.AbstractCodeGen.gen_code` | دالة |
| `بيسمي_كوديجين_أساس_مجرد_كود_جين_نص_2_صحيح` | `pysmi.codegen.base.AbstractCodeGen.str2int` | دالة |
| `بيسمي_كوديجين_أساس_مجرد_كود_جين_هل_بيناري` | `pysmi.codegen.base.AbstractCodeGen.is_binary` | دالة |
| `بيسمي_كوديجين_أساس_مجرد_كود_جين_هل_هيكس` | `pysmi.codegen.base.AbstractCodeGen.is_hex` | دالة |
| `بيسمي_كوديجين_بيسنمب_بي_سنمب_كود_جين` | `pysmi.codegen.pysnmp.PySnmpCodeGen` | دالة |
| `بيسمي_كوديجين_بيسنمب_بي_سنمب_كود_جين_جين_كود` | `pysmi.codegen.pysnmp.PySnmpCodeGen.gen_code` | دالة |
| `بيسمي_كوديجين_جسوندوك_جسون_كود_جين` | `pysmi.codegen.jsondoc.JsonCodeGen` | دالة |
| `بيسمي_كوديجين_جسوندوك_جسون_كود_جين_جين_فهرس` | `pysmi.codegen.jsondoc.JsonCodeGen.gen_index` | دالة |
| `بيسمي_كوديجين_جسوندوك_جسون_كود_جين_جين_كود` | `pysmi.codegen.jsondoc.JsonCodeGen.gen_code` | دالة |
| `بيسمي_كوديجين_جفيلتيرس_بيتسترينج` | `pysmi.codegen.jfilters.bitstring` | دالة |
| `بيسمي_كوديجين_جفيلتيرس_بيثونستر` | `pysmi.codegen.jfilters.pythonstr` | دالة |
| `بيسمي_كوديجين_جفيلتيرس_بيثونسيم` | `pysmi.codegen.jfilters.pythonsym` | دالة |
| `بيسمي_كوديجين_جفيلتيرس_كابفيرست` | `pysmi.codegen.jfilters.capfirst` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين` | `pysmi.codegen.symtable.SymtableCodeGen` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_بريب_بيانات` | `pysmi.codegen.symtable.SymtableCodeGen.prep_data` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_آخر_وبداتيد` | `pysmi.codegen.symtable.SymtableCodeGen.gen_last_updated` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_أقصى_اكسيس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_max_access` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_اجينت_كابابيليتيس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_agent_capabilities` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_بيت_ناميس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_bit_names` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_بيتس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_bits` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_تراب_نوع` | `pysmi.codegen.symtable.SymtableCodeGen.gen_trap_type` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_تسلسل` | `pysmi.codegen.symtable.SymtableCodeGen.gen_sequence` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ديسبلي_هينت` | `pysmi.codegen.symtable.SymtableCodeGen.gen_display_hint` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ديسكريبتيون` | `pysmi.codegen.symtable.SymtableCodeGen.gen_description` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ديف_فال` | `pysmi.codegen.symtable.SymtableCodeGen.gen_def_val` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_رو` | `pysmi.codegen.symtable.SymtableCodeGen.gen_row` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ريفيرينك` | `pysmi.codegen.symtable.SymtableCodeGen.gen_reference` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ريفيسيونس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_revisions` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ستاتوس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_status` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_سيمبل_سينتاكس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_simple_syntax` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ضرب_ريليس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_product_release` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_فهرس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_index` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_قيمة_ديكلاراتيون` | `pysmi.codegen.symtable.SymtableCodeGen.gen_value_declaration` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_كود` | `pysmi.codegen.symtable.SymtableCodeGen.gen_code` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_كومبليانسيس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_compliances` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_كونتاكت_معلومات` | `pysmi.codegen.symtable.SymtableCodeGen.gen_contact_info` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_كونسيبتوال_تابل` | `pysmi.codegen.symtable.SymtableCodeGen.gen_conceptual_table` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_مودول_كومبليانك` | `pysmi.codegen.symtable.SymtableCodeGen.gen_module_compliance` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_مودول_يدينتيتي` | `pysmi.codegen.symtable.SymtableCodeGen.gen_module_identity` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_نوتيفيكاتيون_جمّع` | `pysmi.codegen.symtable.SymtableCodeGen.gen_notification_group` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_نوتيفيكاتيون_نوع` | `pysmi.codegen.symtable.SymtableCodeGen.gen_notification_type` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_نوع_ديكلاراتيون` | `pysmi.codegen.symtable.SymtableCodeGen.gen_type_declaration` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_نوع_ديكلاراتيون_رهس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_type_declaration_rhs` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_وبجيكت_جمّع` | `pysmi.codegen.symtable.SymtableCodeGen.gen_object_group` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_وبجيكت_نوع` | `pysmi.codegen.symtable.SymtableCodeGen.gen_object_type` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_وبجيكت_يدينتيتي` | `pysmi.codegen.symtable.SymtableCodeGen.gen_object_identity` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_وبجيكتس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_objects` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ورجانيزاتيون` | `pysmi.codegen.symtable.SymtableCodeGen.gen_organization` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_وقت` | `pysmi.codegen.symtable.SymtableCodeGen.gen_time` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_وكتيتسترينج_سوبتيب` | `pysmi.codegen.symtable.SymtableCodeGen.gen_octetstring_subtype` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ونيتس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_units` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ويد` | `pysmi.codegen.symtable.SymtableCodeGen.gen_oid` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_يمبورتس` | `pysmi.codegen.symtable.SymtableCodeGen.gen_imports` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ينتيجير_سوبتيب` | `pysmi.codegen.symtable.SymtableCodeGen.gen_integer_subtype` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_جين_ينوم_سبيك` | `pysmi.codegen.symtable.SymtableCodeGen.gen_enum_spec` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_ريج_بوستبونيد_سيمس` | `pysmi.codegen.symtable.SymtableCodeGen.reg_postponed_syms` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_ريج_سيم` | `pysmi.codegen.symtable.SymtableCodeGen.reg_sym` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_سيم_ترانس` | `pysmi.codegen.symtable.SymtableCodeGen.sym_trans` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_كل_بارينتس_يكسيستس` | `pysmi.codegen.symtable.SymtableCodeGen.all_parents_exists` | دالة |
| `بيسمي_كوديجين_سيمتابل_سيمتابل_كود_جين_كوريكت_بوستبونيد_سيمس` | `pysmi.codegen.symtable.SymtableCodeGen.correct_postponed_syms` | دالة |
| `بيسمي_كوديجين_نول_نول_كود_جين` | `pysmi.codegen.null.NullCodeGen` | دالة |
| `بيسمي_كوديجين_نول_نول_كود_جين_جين_فهرس` | `pysmi.codegen.null.NullCodeGen.gen_index` | دالة |
| `بيسمي_كوديجين_نول_نول_كود_جين_جين_كود` | `pysmi.codegen.null.NullCodeGen.gen_code` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين` | `pysmi.codegen.intermediate.IntermediateCodeGen` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_أضف_إلى_يكسبورتس` | `pysmi.codegen.intermediate.IntermediateCodeGen.add_to_exports` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_بروسيس_ديفال` | `pysmi.codegen.intermediate.IntermediateCodeGen.process_defval` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_بريب_بيانات` | `pysmi.codegen.intermediate.IntermediateCodeGen.prep_data` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جلب_أساس_نوع` | `pysmi.codegen.intermediate.IntermediateCodeGen.get_base_type` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_آخر_وبداتيد` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_last_updated` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_أقصى_اكسيس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_max_access` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_اجينت_كابابيليتيس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_agent_capabilities` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_بيت_ناميس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_bit_names` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_بيتس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_bits` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_تابل_فهرس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_table_index` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_تراب_نوع` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_trap_type` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_تسلسل` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_sequence` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ديسبلي_هينت` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_display_hint` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ديسكريبتيون` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_description` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ديف_فال` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_def_val` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_رو` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_row` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ريفيرينك` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_reference` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ريفيسيونس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_revisions` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ستاتوس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_status` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_سيمبل_سينتاكس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_simple_syntax` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ضرب_ريليس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_product_release` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_قيمة_ديكلاراتيون` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_value_declaration` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_كود` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_code` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_كومبليانسيس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_compliances` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_كونتاكت_معلومات` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_contact_info` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_كونسيبتوال_تابل` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_conceptual_table` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_مودول_كومبليانك` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_module_compliance` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_مودول_يدينتيتي` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_module_identity` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_نوتيفيكاتيون_جمّع` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_notification_group` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_نوتيفيكاتيون_نوع` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_notification_type` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_نوع_ديكلاراتيون` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_type_declaration` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_نوع_ديكلاراتيون_رهس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_type_declaration_rhs` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_نوميريك_ويد` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_numeric_oid` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_وبجيكت_جمّع` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_object_group` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_وبجيكت_نوع` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_object_type` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_وبجيكت_يدينتيتي` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_object_identity` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_وبجيكتس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_objects` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ورجانيزاتيون` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_organization` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_وقت` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_time` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_وكتيتسترينج_سوبتيب` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_octetstring_subtype` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ونيتس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_units` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ويد` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_oid` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_يمبورتس` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_imports` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ينتيجير_سوبتيب` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_integer_subtype` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_جين_ينوم_سبيك` | `pysmi.codegen.intermediate.IntermediateCodeGen.gen_enum_spec` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_ريج_سيم` | `pysmi.codegen.intermediate.IntermediateCodeGen.reg_sym` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_هل_نوع_ديريفيد_فروم_تك` | `pysmi.codegen.intermediate.IntermediateCodeGen.is_type_derived_from_tc` | دالة |
| `بيسمي_كوديجين_ينتيرميديات_ينتيرميديات_كود_جين_هل_ين_مدى` | `pysmi.codegen.intermediate.IntermediateCodeGen.is_in_range` | دالة |
| `بيسمي_كومبات_ديكود` | `pysmi.compat.decode` | دالة |
| `بيسمي_كومبات_ينكود` | `pysmi.compat.encode` | دالة |
| `بيسمي_كومبيلير_ميب_ستاتوس` | `pysmi.compiler.MibStatus` | دالة |
| `بيسمي_كومبيلير_ميب_ستاتوس_ضبط_خيارات` | `pysmi.compiler.MibStatus.set_options` | دالة |
| `بيسمي_كومبيلير_ميب_كومبيلير` | `pysmi.compiler.MibCompiler` | دالة |
| `بيسمي_كومبيلير_ميب_كومبيلير_أضف_بورويرس` | `pysmi.compiler.MibCompiler.add_borrowers` | دالة |
| `بيسمي_كومبيلير_ميب_كومبيلير_أضف_ساورسيس` | `pysmi.compiler.MibCompiler.add_sources` | دالة |
| `بيسمي_كومبيلير_ميب_كومبيلير_أضف_سيرتشيرس` | `pysmi.compiler.MibCompiler.add_searchers` | دالة |
| `بيسمي_كومبيلير_ميب_كومبيلير_بويلد_فهرس` | `pysmi.compiler.MibCompiler.build_index` | دالة |
| `بيسمي_كومبيلير_ميب_كومبيلير_كومبيل` | `pysmi.compiler.MibCompiler.compile` | دالة |
| `بيسمي_ليكسير_أساس_مجرد_ليكسير` | `pysmi.lexer.base.AbstractLexer` | دالة |
| `بيسمي_ليكسير_أساس_مجرد_ليكسير_ريسيت` | `pysmi.lexer.base.AbstractLexer.reset` | دالة |
| `بيسمي_ليكسير_سمي_سمي_V_2_ليكسير` | `pysmi.lexer.smi.SmiV2Lexer` | دالة |
| `بيسمي_ليكسير_سمي_سمي_V_2_ليكسير_ريسيت` | `pysmi.lexer.smi.SmiV2Lexer.reset` | دالة |
| `بيسمي_ليكسير_سمي_ليكسير_فاكتوري` | `pysmi.lexer.smi.lexerFactory` | دالة |
| `بيسمي_ميبينفو_ميب_معلومات` | `pysmi.mibinfo.MibInfo` | دالة |
| `بيسمي_وريتير_أساس_مجرد_وريتير` | `pysmi.writer.base.AbstractWriter` | دالة |
| `بيسمي_وريتير_أساس_مجرد_وريتير_بوت_بيانات` | `pysmi.writer.base.AbstractWriter.put_data` | دالة |
| `بيسمي_وريتير_أساس_مجرد_وريتير_جلب_بيانات` | `pysmi.writer.base.AbstractWriter.get_data` | دالة |
| `بيسمي_وريتير_أساس_مجرد_وريتير_ضبط_خيارات` | `pysmi.writer.base.AbstractWriter.set_options` | دالة |
| `بيسمي_وريتير_بيفيل_بي_ملف_وريتير` | `pysmi.writer.pyfile.PyFileWriter` | دالة |
| `بيسمي_وريتير_بيفيل_بي_ملف_وريتير_بوت_بيانات` | `pysmi.writer.pyfile.PyFileWriter.put_data` | دالة |
| `بيسمي_وريتير_بيفيل_بي_ملف_وريتير_جلب_بيانات` | `pysmi.writer.pyfile.PyFileWriter.get_data` | دالة |
| `بيسمي_وريتير_رد_نداء_رد_نداء_وريتير` | `pysmi.writer.callback.CallbackWriter` | دالة |
| `بيسمي_وريتير_رد_نداء_رد_نداء_وريتير_بوت_بيانات` | `pysmi.writer.callback.CallbackWriter.put_data` | دالة |
| `بيسمي_وريتير_رد_نداء_رد_نداء_وريتير_جلب_بيانات` | `pysmi.writer.callback.CallbackWriter.get_data` | دالة |
| `بيسمي_وريتير_لوكالفيل_ملف_وريتير` | `pysmi.writer.localfile.FileWriter` | دالة |
| `بيسمي_وريتير_لوكالفيل_ملف_وريتير_بوت_بيانات` | `pysmi.writer.localfile.FileWriter.put_data` | دالة |
| `بيسمي_وريتير_لوكالفيل_ملف_وريتير_جلب_بيانات` | `pysmi.writer.localfile.FileWriter.get_data` | دالة |
| `بيسمي_يمبليسيت_يمبورتس_أضف_يمبورت` | `pysmi.implicit_imports.add_import` | دالة |
| `بيسمي_يمبليسيت_يمبورتس_ابلي_كونست_يمبورتس` | `pysmi.implicit_imports.apply_const_imports` | دالة |
| `بيسمي_يمبليسيت_يمبورتس_ابلي_يمبليسيت_يمبورتس` | `pysmi.implicit_imports.apply_implicit_imports` | دالة |
| `بيسمي_إعداد_صارم_MODE` | `pysmi.config.STRICT_MODE` | ثابت |
| `بيسمي_بارسير_لارك_بارسير_ونسيجنيد32_MAX` | `pysmi.parser.lark_parser.UNSIGNED32_MAX` | ثابت |
| `بيسمي_بارسير_لارك_بارسير_ونسيجنيد64_MAX` | `pysmi.parser.lark_parser.UNSIGNED64_MAX` | ثابت |
| `بيسمي_ديبوج_FLAG_ALL` | `pysmi.debug.FLAG_ALL` | ثابت |
| `بيسمي_ديبوج_FLAG_LEXER` | `pysmi.debug.FLAG_LEXER` | ثابت |
| `بيسمي_ديبوج_FLAG_NONE` | `pysmi.debug.FLAG_NONE` | ثابت |
| `بيسمي_ديبوج_FLAG_بارسير` | `pysmi.debug.FLAG_PARSER` | ثابت |
| `بيسمي_ديبوج_FLAG_بوروير` | `pysmi.debug.FLAG_BORROWER` | ثابت |
| `بيسمي_ديبوج_FLAG_جرامار` | `pysmi.debug.FLAG_GRAMMAR` | ثابت |
| `بيسمي_ديبوج_FLAG_ريدير` | `pysmi.debug.FLAG_READER` | ثابت |
| `بيسمي_ديبوج_FLAG_سيرتشير` | `pysmi.debug.FLAG_SEARCHER` | ثابت |
| `بيسمي_ديبوج_FLAG_كوديجين` | `pysmi.debug.FLAG_CODEGEN` | ثابت |
| `بيسمي_ديبوج_FLAG_كومبيلير` | `pysmi.debug.FLAG_COMPILER` | ثابت |
| `بيسمي_ديبوج_FLAG_وريتير` | `pysmi.debug.FLAG_WRITER` | ثابت |
| `بيسمي_ريدير_هتبكلينت_هتب_ريدير_MIB_MAGIC` | `pysmi.reader.httpclient.HttpReader.MIB_MAGIC` | ثابت |
| `بيسمي_سيرتشير_بيباكاج_PY_MAGIC_رقم` | `pysmi.searcher.pypackage.PY_MAGIC_NUMBER` | ثابت |
| `بيسمي_سيرتشير_بيفيل_PY_MAGIC_رقم` | `pysmi.searcher.pyfile.PY_MAGIC_NUMBER` | ثابت |
| `بيسمي_كوديجين_أساس_ريسيرفيد_كيوردس_بريفيكس` | `pysmi.codegen.base.RESERVED_KEYWORDS_PREFIX` | ثابت |
| `بيسمي_كوديجين_بيسنمب_بي_سنمب_كود_جين_تيمبلات_NAME` | `pysmi.codegen.pysnmp.PySnmpCodeGen.TEMPLATE_NAME` | ثابت |
| `بيسمي_كوديجين_جسوندوك_جسون_كود_جين_تيمبلات_NAME` | `pysmi.codegen.jsondoc.JsonCodeGen.TEMPLATE_NAME` | ثابت |
