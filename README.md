Last updated: 2026-12-06

# مكتبة formualizer للغة APL

مكتبة formualizer للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `formualizer`.

## التثبيت

```
عمار مكتبة تحميل formualizer
```

أو من داخل مشروعك:

```apl
استورد formualizer
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `formualizer`، فلازم تكون متسطبة:

```
pip install formualizer
```

## الكلمات اللي بتضيفها

**258 عنصراً عربياً** (الدوال: 254، الثوابت: 4).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فورمواليزير_بارسير_خطأ` | `formualizer.ParserError` | دالة |
| `فورمواليزير_توكينيزير_خطأ` | `formualizer.TokenizerError` | دالة |
| `فورمواليزير_ديبيندينسي_حالة_ونافيلابل_خطأ` | `formualizer.DependencyStateUnavailableError` | دالة |
| `فورمواليزير_ريكالك_الريدي_بيندينج_خطأ` | `formualizer.RecalcAlreadyPendingError` | دالة |
| `فورمواليزير_ريكالك_جوب_اكتيف_خطأ` | `formualizer.RecalcJobActiveError` | دالة |
| `فورمواليزير_ريكالك_جوب_خطأ` | `formualizer.RecalcJobError` | دالة |
| `فورمواليزير_شيت_بورت_خطأ` | `formualizer.SheetPortError` | دالة |
| `فورمواليزير_شيت_بورت_كونسترينت_خطأ` | `formualizer.SheetPortConstraintError` | دالة |
| `فورمواليزير_شيت_بورت_مانيفيست_خطأ` | `formualizer.SheetPortManifestError` | دالة |
| `فورمواليزير_شيت_بورت_وركبوك_خطأ` | `formualizer.SheetPortWorkbookError` | دالة |
| `فورمواليزير_شيت_نوت_فاوند_خطأ` | `formualizer.SheetNotFoundError` | دالة |
| `فورمواليزير_شيتبورت_اسم` | `formualizer.sheetport.name` | دالة |
| `فورمواليزير_شيتبورت_اوتبوت` | `formualizer.sheetport.Output` | دالة |
| `فورمواليزير_شيتبورت_تابل` | `formualizer.sheetport.table` | دالة |
| `فورمواليزير_شيتبورت_تابل_من` | `formualizer.sheetport.table_of` | دالة |
| `فورمواليزير_شيتبورت_ريكورد_من` | `formualizer.sheetport.record_of` | دالة |
| `فورمواليزير_شيتبورت_ستروكت_ريف` | `formualizer.sheetport.struct_ref` | دالة |
| `فورمواليزير_شيتبورت_كولومن` | `formualizer.sheetport.column` | دالة |
| `فورمواليزير_شيتبورت_لياوت` | `formualizer.sheetport.layout` | دالة |
| `فورمواليزير_شيتبورت_مانيفيست` | `formualizer.sheetport.Manifest` | دالة |
| `فورمواليزير_شيتبورت_مانيفيست_إلى_قاموس` | `formualizer.sheetport.Manifest.to_dict` | دالة |
| `فورمواليزير_شيتبورت_مانيفيست_إلى_يامل` | `formualizer.sheetport.Manifest.to_yaml` | دالة |
| `فورمواليزير_شيتبورت_مانيفيست_فروم_قاموس` | `formualizer.sheetport.Manifest.from_dict` | دالة |
| `فورمواليزير_شيتبورت_مانيفيست_فروم_يامل` | `formualizer.sheetport.Manifest.from_yaml` | دالة |
| `فورمواليزير_شيتبورت_مدى_من` | `formualizer.sheetport.range_of` | دالة |
| `فورمواليزير_شيتبورت_ينبوت` | `formualizer.sheetport.Input` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود` | `formualizer.formualizer_py.ASTNode` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_إلى_فورمولا` | `formualizer.formualizer_py.ASTNode.to_formula` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_إلى_قاموس` | `formualizer.formualizer_py.ASTNode.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_بريتي` | `formualizer.formualizer_py.ASTNode.pretty` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_تشيلدرين` | `formualizer.formualizer_py.ASTNode.children` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_جلب_ريفيرينك` | `formualizer.formualizer_py.ASTNode.get_reference` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_جلب_ريفيرينك_نص` | `formualizer.formualizer_py.ASTNode.get_reference_string` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_جلب_ساورك_توكين` | `formualizer.formualizer_py.ASTNode.get_source_token` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_جلب_فونكتيون_اسم` | `formualizer.formualizer_py.ASTNode.get_function_name` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_جلب_ليتيرال_قيمة` | `formualizer.formualizer_py.ASTNode.get_literal_value` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_جلب_وبيراتور` | `formualizer.formualizer_py.ASTNode.get_operator` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_فينجيربرينت` | `formualizer.formualizer_py.ASTNode.fingerprint` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_نود_نوع` | `formualizer.formualizer_py.ASTNode.node_type` | دالة |
| `فورمواليزير_فورمواليزير_بي_AST_نود_والك_ريفس` | `formualizer.formualizer_py.ASTNode.walk_refs` | دالة |
| `فورمواليزير_فورمواليزير_بي_اسم_ريسولوتيون` | `formualizer.formualizer_py.NameResolution` | دالة |
| `فورمواليزير_فورمواليزير_بي_اسم_ريسولوتيون_إلى_قاموس` | `formualizer.formualizer_py.NameResolution.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_اسم_ريسولوتيون_كيند` | `formualizer.formualizer_py.NameResolutionKind` | دالة |
| `فورمواليزير_فورمواليزير_بي_اكتب_مدى_ريبورت` | `formualizer.formualizer_py.WriteRangeReport` | دالة |
| `فورمواليزير_فورمواليزير_بي_بارس` | `formualizer.formualizer_py.parse` | دالة |
| `فورمواليزير_فورمواليزير_بي_بارس_فورمولا` | `formualizer.formualizer_py.parse_formula` | دالة |
| `فورمواليزير_فورمواليزير_بي_بارسير` | `formualizer.formualizer_py.Parser` | دالة |
| `فورمواليزير_فورمواليزير_بي_بارسير_بارس_توكينس` | `formualizer.formualizer_py.Parser.parse_tokens` | دالة |
| `فورمواليزير_فورمواليزير_بي_بارسير_بارس_نص` | `formualizer.formualizer_py.Parser.parse_string` | دالة |
| `فورمواليزير_فورمواليزير_بي_بروفينانك` | `formualizer.formualizer_py.Provenance` | دالة |
| `فورمواليزير_فورمواليزير_بي_بريسيدينت` | `formualizer.formualizer_py.Precedent` | دالة |
| `فورمواليزير_فورمواليزير_بي_بريسيدينت_إلى_قاموس` | `formualizer.formualizer_py.Precedent.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_بريسيدينت_ريبورت` | `formualizer.formualizer_py.PrecedentReport` | دالة |
| `فورمواليزير_فورمواليزير_بي_بريسيدينت_ريبورت_إلى_قاموس` | `formualizer.formualizer_py.PrecedentReport.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_تابل_ريف` | `formualizer.formualizer_py.TableRef` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_جراف` | `formualizer.formualizer_py.TraceGraph` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_جراف_إلى_قاموس` | `formualizer.formualizer_py.TraceGraph.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_ديريكتيون` | `formualizer.formualizer_py.TraceDirection` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_لينك` | `formualizer.formualizer_py.TraceLink` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_لينك_إلى_قاموس` | `formualizer.formualizer_py.TraceLink.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_لينك_تارجيت` | `formualizer.formualizer_py.TraceLinkTarget` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_لينك_تارجيت_إلى_قاموس` | `formualizer.formualizer_py.TraceLinkTarget.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_لينك_كيند` | `formualizer.formualizer_py.TraceLinkKind` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_لينك_كيند_إلى_قاموس` | `formualizer.formualizer_py.TraceLinkKind.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_لينك_كيند_نوع` | `formualizer.formualizer_py.TraceLinkKindType` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نود` | `formualizer.formualizer_py.TraceNode` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نود_إلى_قاموس` | `formualizer.formualizer_py.TraceNode.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نوديس` | `formualizer.formualizer_py.TraceNodes` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نوديس_تكرار` | `formualizer.formualizer_py.TraceNodesIter` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نوديس_جلب` | `formualizer.formualizer_py.TraceNodes.get` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نوديس_عناصر` | `formualizer.formualizer_py.TraceNodes.items` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نوديس_قيم` | `formualizer.formualizer_py.TraceNodes.values` | دالة |
| `فورمواليزير_فورمواليزير_بي_تراك_نوديس_مفاتيح` | `formualizer.formualizer_py.TraceNodes.keys` | دالة |
| `فورمواليزير_فورمواليزير_بي_ترونكاتيون_ريبورت` | `formualizer.formualizer_py.TruncationReport` | دالة |
| `فورمواليزير_فورمواليزير_بي_ترونكاتيون_ريبورت_إلى_قاموس` | `formualizer.formualizer_py.TruncationReport.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكين` | `formualizer.formualizer_py.Token` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكين_إلى_قاموس` | `formualizer.formualizer_py.Token.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكين_جلب_بريسيدينك` | `formualizer.formualizer_py.Token.get_precedence` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكين_سوب_نوع` | `formualizer.formualizer_py.TokenSubType` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكين_نوع` | `formualizer.formualizer_py.TokenType` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكين_هل_وبيراتور` | `formualizer.formualizer_py.Token.is_operator` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكينيز` | `formualizer.formualizer_py.tokenize` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكينيزير` | `formualizer.formualizer_py.Tokenizer` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكينيزير_تكرار` | `formualizer.formualizer_py.TokenizerIter` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكينيزير_توكينس` | `formualizer.formualizer_py.Tokenizer.tokens` | دالة |
| `فورمواليزير_فورمواليزير_بي_توكينيزير_ريندير` | `formualizer.formualizer_py.Tokenizer.render` | دالة |
| `فورمواليزير_فورمواليزير_بي_حالة_ستامب` | `formualizer.formualizer_py.StateStamp` | دالة |
| `فورمواليزير_فورمواليزير_بي_حالة_ستامب_إلى_قاموس` | `formualizer.formualizer_py.StateStamp.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_حمّل_وركبوك` | `formualizer.formualizer_py.load_workbook` | دالة |
| `فورمواليزير_فورمواليزير_بي_حمّل_وركبوك_بايتات` | `formualizer.formualizer_py.load_workbook_bytes` | دالة |
| `فورمواليزير_فورمواليزير_بي_دورة_تيليميتري` | `formualizer.formualizer_py.CycleTelemetry` | دالة |
| `فورمواليزير_فورمواليزير_بي_ديبيندينت` | `formualizer.formualizer_py.Dependent` | دالة |
| `فورمواليزير_فورمواليزير_بي_ديبيندينت_إلى_قاموس` | `formualizer.formualizer_py.Dependent.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_ديبيندينتس_ريبورت` | `formualizer.formualizer_py.DependentsReport` | دالة |
| `فورمواليزير_فورمواليزير_بي_ديبيندينتس_ريبورت_إلى_قاموس` | `formualizer.formualizer_py.DependentsReport.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريف_والكير` | `formualizer.formualizer_py.RefWalker` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريفيرينك_كيند` | `formualizer.formualizer_py.ReferenceKind` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_اوتكوم` | `formualizer.formualizer_py.RecalcOutcome` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_جوب` | `formualizer.formualizer_py.RecalcJob` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_جوب_بريوريتيز` | `formualizer.formualizer_py.RecalcJob.prioritize` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_جوب_تكرار` | `formualizer.formualizer_py.RecalcJob.iter` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_جوب_ستيب` | `formualizer.formualizer_py.RecalcJob.step` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_جوب_كانسيل` | `formualizer.formualizer_py.RecalcJob.cancel` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_مكرر` | `formualizer.formualizer_py.RecalcIterator` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالك_نتيجة` | `formualizer.formualizer_py.RecalcResult` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالكولات_كسلسكس_بايتات` | `formualizer.formualizer_py.recalculate_xlsx_bytes` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالكولات_كسلسكس_ملف` | `formualizer.formualizer_py.recalculate_xlsx_file` | دالة |
| `فورمواليزير_فورمواليزير_بي_ريكالكولات_ملف` | `formualizer.formualizer_py.recalculate_file` | دالة |
| `فورمواليزير_فورمواليزير_بي_سبيل_رول` | `formualizer.formualizer_py.SpillRole` | دالة |
| `فورمواليزير_فورمواليزير_بي_سبيل_رول_إلى_قاموس` | `formualizer.formualizer_py.SpillRole.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_سبيل_رول_كيند` | `formualizer.formualizer_py.SpillRoleKind` | دالة |
| `فورمواليزير_فورمواليزير_بي_ستالينيس` | `formualizer.formualizer_py.Staleness` | دالة |
| `فورمواليزير_فورمواليزير_بي_ستيب_بروجريس` | `formualizer.formualizer_py.StepProgress` | دالة |
| `فورمواليزير_فورمواليزير_بي_ستيب_ريبورت` | `formualizer.formualizer_py.StepReport` | دالة |
| `فورمواليزير_فورمواليزير_بي_سلو_ونيت_ريبورت` | `formualizer.formualizer_py.SlowUnitReport` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيل` | `formualizer.formualizer_py.Cell` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيل_ريف` | `formualizer.formualizer_py.CellRef` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيل_ريف_فروم_نص` | `formualizer.formualizer_py.CellRef.from_string` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيل_سنابشوت` | `formualizer.formualizer_py.CellSnapshot` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيل_سنابشوت_إلى_قاموس` | `formualizer.formualizer_py.CellSnapshot.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيل_سنابشوت_ريبورت` | `formualizer.formualizer_py.CellSnapshotReport` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيل_سنابشوت_ريبورت_إلى_قاموس` | `formualizer.formualizer_py.CellSnapshotReport.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيمانتيك_ريفيرينك` | `formualizer.formualizer_py.SemanticReference` | دالة |
| `فورمواليزير_فورمواليزير_بي_سيمانتيك_ريفيرينك_إلى_قاموس` | `formualizer.formualizer_py.SemanticReference.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت` | `formualizer.formualizer_py.Sheet` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون` | `formualizer.formualizer_py.SheetPortSession` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_اقرأ_اوتبوتس` | `formualizer.formualizer_py.SheetPortSession.read_outputs` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_اقرأ_ينبوتس` | `formualizer.formualizer_py.SheetPortSession.read_inputs` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_اكتب_ينبوتس` | `formualizer.formualizer_py.SheetPortSession.write_inputs` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_ديسكريب_بورتس` | `formualizer.formualizer_py.SheetPortSession.describe_ports` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_فروم_مانيفيست_مسار` | `formualizer.formualizer_py.SheetPortSession.from_manifest_path` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_فروم_مانيفيست_يامل` | `formualizer.formualizer_py.SheetPortSession.from_manifest_yaml` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_مانيفيست_إلى_يامل` | `formualizer.formualizer_py.SheetPortSession.manifest_to_yaml` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_مانيفيست_فروم_يامل` | `formualizer.formualizer_py.SheetPortSession.manifest_from_yaml` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_بورت_سيسيون_يفالوات_ونك` | `formualizer.formualizer_py.SheetPortSession.evaluate_once` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_جلب_سيل` | `formualizer.formualizer_py.Sheet.get_cell` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_جلب_فورمولاس` | `formualizer.formualizer_py.Sheet.get_formulas` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_جلب_قيم` | `formualizer.formualizer_py.Sheet.get_values` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_ضبط_سيلس` | `formualizer.formualizer_py.Sheet.set_cells` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_ضبط_فورمولا` | `formualizer.formualizer_py.Sheet.set_formula` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_ضبط_فورمولاس_باتش` | `formualizer.formualizer_py.Sheet.set_formulas_batch` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_ضبط_قيم` | `formualizer.formualizer_py.Sheet.set_values` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_ضبط_قيم_باتش` | `formualizer.formualizer_py.Sheet.set_values_batch` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_ضبط_قيمة` | `formualizer.formualizer_py.Sheet.set_value` | دالة |
| `فورمواليزير_فورمواليزير_بي_شيت_ضبط_كولومنس` | `formualizer.formualizer_py.Sheet.set_columns` | دالة |
| `فورمواليزير_فورمواليزير_بي_فورمولا_دياليكت` | `formualizer.formualizer_py.FormulaDialect` | دالة |
| `فورمواليزير_فورمواليزير_بي_كانسيل_توكين` | `formualizer.formualizer_py.CancelToken` | دالة |
| `فورمواليزير_فورمواليزير_بي_كانسيل_توكين_كانسيل` | `formualizer.formualizer_py.CancelToken.cancel` | دالة |
| `فورمواليزير_فورمواليزير_بي_كسلسكس_مسار_ساورك` | `formualizer.formualizer_py.XlsxPathSource` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة` | `formualizer.formualizer_py.LiteralValue` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_إلى_بيثون` | `formualizer.formualizer_py.LiteralValue.to_python` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_اري` | `formualizer.formualizer_py.LiteralValue.array` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_اس_رقم` | `formualizer.formualizer_py.LiteralValue.as_number` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_اس_صحيح` | `formualizer.formualizer_py.LiteralValue.as_int` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_بولين` | `formualizer.formualizer_py.LiteralValue.boolean` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_تاريخ` | `formualizer.formualizer_py.LiteralValue.date` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_تاريخ_ووقت` | `formualizer.formualizer_py.LiteralValue.datetime` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_خطأ` | `formualizer.formualizer_py.LiteralValue.error` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_دوراتيون` | `formualizer.formualizer_py.LiteralValue.duration` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_رقم` | `formualizer.formualizer_py.LiteralValue.number` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_صحيح` | `formualizer.formualizer_py.LiteralValue.int` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_نص` | `formualizer.formualizer_py.LiteralValue.text` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_وقت` | `formualizer.formualizer_py.LiteralValue.time` | دالة |
| `فورمواليزير_فورمواليزير_بي_ليتيرال_قيمة_يمبتي` | `formualizer.formualizer_py.LiteralValue.empty` | دالة |
| `فورمواليزير_فورمواليزير_بي_لير_معلومات` | `formualizer.formualizer_py.LayerInfo` | دالة |
| `فورمواليزير_فورمواليزير_بي_لينك_ديسبوسيتيون` | `formualizer.formualizer_py.LinkDisposition` | دالة |
| `فورمواليزير_فورمواليزير_بي_مدى_ادريس` | `formualizer.formualizer_py.RangeAddress` | دالة |
| `فورمواليزير_فورمواليزير_بي_مدى_باج` | `formualizer.formualizer_py.RangePage` | دالة |
| `فورمواليزير_فورمواليزير_بي_مدى_باج_إلى_قاموس` | `formualizer.formualizer_py.RangePage.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_مدى_ريف` | `formualizer.formualizer_py.RangeRef` | دالة |
| `فورمواليزير_فورمواليزير_بي_ناميد_مدى_ريف` | `formualizer.formualizer_py.NamedRangeRef` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك` | `formualizer.formualizer_py.Workbook` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_آخر_دورة_تيليميتري` | `formualizer.formualizer_py.Workbook.last_cycle_telemetry` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_أضف_تابل` | `formualizer.formualizer_py.Workbook.add_table` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_أضف_شيت` | `formualizer.formualizer_py.Workbook.add_sheet` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_أغلق_بريسيرفينج` | `formualizer.formualizer_py.Workbook.close_preserving` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_إعداد` | `formualizer.formualizer_py.WorkbookConfig` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_إلى_بريسيرفيد_كسلسكس_بايتات` | `formualizer.formualizer_py.Workbook.to_preserved_xlsx_bytes` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_إلى_كسلسكس_بايتات` | `formualizer.formualizer_py.Workbook.to_xlsx_bytes` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ابلي_بريسيرفينج_يديتس` | `formualizer.formualizer_py.Workbook.apply_preserving_edits` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_افتح_بريسيرفينج` | `formualizer.formualizer_py.Workbook.open_preserving` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_بداية_اكتيون` | `formualizer.formualizer_py.Workbook.begin_action` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_بداية_ريكالك` | `formualizer.formualizer_py.Workbook.begin_recalc` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_بريسيدينتس` | `formualizer.formualizer_py.Workbook.precedents` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_بريسيرفاتيون_ستاتوس` | `formualizer.formualizer_py.Workbook.preservation_status` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_بيندينج_سيلس_ين_ريكت` | `formualizer.formualizer_py.Workbook.pending_cells_in_rect` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_تابليس` | `formualizer.formualizer_py.Workbook.tables` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_تراك` | `formualizer.formualizer_py.Workbook.trace` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_جلب_فورمولا` | `formualizer.formualizer_py.Workbook.get_formula` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_جلب_قيمة` | `formualizer.formualizer_py.Workbook.get_value` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_جلب_ناميد_رانجيس` | `formualizer.formualizer_py.Workbook.get_named_ranges` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_جلب_يفال_بلان` | `formualizer.formualizer_py.Workbook.get_eval_plan` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_حمّل_مسار` | `formualizer.formualizer_py.Workbook.load_path` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ديبيندينتس` | `formualizer.formualizer_py.Workbook.dependents` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ريجيستير_فونكتيون` | `formualizer.formualizer_py.Workbook.register_function` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ريدو` | `formualizer.formualizer_py.Workbook.redo` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ريسيت_كانسيل` | `formualizer.formualizer_py.Workbook.reset_cancel` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ريفيرت_بريسيرفينج_سيل` | `formualizer.formualizer_py.Workbook.revert_preserving_cell` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ريكالك` | `formualizer.formualizer_py.Workbook.recalc` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ساف_بريسيرفينج` | `formualizer.formualizer_py.Workbook.save_preserving` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_شيت` | `formualizer.formualizer_py.Workbook.sheet` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_اكتور_يد` | `formualizer.formualizer_py.Workbook.set_actor_id` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_تشانجيلوج_ينابليد` | `formualizer.formualizer_py.Workbook.set_changelog_enabled` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_تيمبورال_يجريس` | `formualizer.formualizer_py.Workbook.set_temporal_egress` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_ديتيرمينيستيك_كلوك` | `formualizer.formualizer_py.Workbook.set_deterministic_clock` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_ريسون` | `formualizer.formualizer_py.Workbook.set_reason` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_سيلس` | `formualizer.formualizer_py.Workbook.set_cells` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_فورمولا` | `formualizer.formualizer_py.Workbook.set_formula` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_فورمولاس_باتش` | `formualizer.formualizer_py.Workbook.set_formulas_batch` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_قيم` | `formualizer.formualizer_py.Workbook.set_values` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_قيم_باتش` | `formualizer.formualizer_py.Workbook.set_values_batch` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_قيمة` | `formualizer.formualizer_py.Workbook.set_value` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_كوريلاتيون_يد` | `formualizer.formualizer_py.Workbook.set_correlation_id` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ضبط_كولومنس` | `formualizer.formualizer_py.Workbook.set_columns` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_فروم_بايتات` | `formualizer.formualizer_py.Workbook.from_bytes` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_فروم_مسار` | `formualizer.formualizer_py.Workbook.from_path` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_قائمة_فونكتيونس` | `formualizer.formualizer_py.Workbook.list_functions` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_كانسيل` | `formualizer.formualizer_py.Workbook.cancel` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_مدى_باج` | `formualizer.formualizer_py.Workbook.range_page` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_نمط` | `formualizer.formualizer_py.WorkbookMode` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_نهاية_اكتيون` | `formualizer.formualizer_py.Workbook.end_action` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_وندو` | `formualizer.formualizer_py.Workbook.undo` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ونريجيستير_فونكتيون` | `formualizer.formualizer_py.Workbook.unregister_function` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_يفالوات_اسينك` | `formualizer.formualizer_py.Workbook.evaluate_async` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_يفالوات_سيل` | `formualizer.formualizer_py.Workbook.evaluate_cell` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_يفالوات_سيلس` | `formualizer.formualizer_py.Workbook.evaluate_cells` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_يفالوات_كل` | `formualizer.formualizer_py.Workbook.evaluate_all` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_يفالوات_كل_ويث_فرق` | `formualizer.formualizer_py.Workbook.evaluate_all_with_delta` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_يملك_بيندينج_ين_ريكت` | `formualizer.formualizer_py.Workbook.has_pending_in_rect` | دالة |
| `فورمواليزير_فورمواليزير_بي_وركبوك_ينسبيكت_سيل` | `formualizer.formualizer_py.Workbook.inspect_cell` | دالة |
| `فورمواليزير_فورمواليزير_بي_وميتيد_عدد` | `formualizer.formualizer_py.OmittedCount` | دالة |
| `فورمواليزير_فورمواليزير_بي_وميتيد_عدد_إلى_قاموس` | `formualizer.formualizer_py.OmittedCount.to_dict` | دالة |
| `فورمواليزير_فورمواليزير_بي_وميتيد_عدد_كيند` | `formualizer.formualizer_py.OmittedCountKind` | دالة |
| `فورمواليزير_فورمواليزير_بي_ونكنون_ريف` | `formualizer.formualizer_py.UnknownRef` | دالة |
| `فورمواليزير_فورمواليزير_بي_يفالواتيون_إعداد` | `formualizer.formualizer_py.EvaluationConfig` | دالة |
| `فورمواليزير_فورمواليزير_بي_يفالواتيون_بلان` | `formualizer.formualizer_py.EvaluationPlan` | دالة |
| `فورمواليزير_فورمواليزير_بي_يفالواتيون_فرق` | `formualizer.formualizer_py.EvaluationDelta` | دالة |
| `فورمواليزير_فورمواليزير_بي_يكسيل_خطأ` | `formualizer.formualizer_py.ExcelError` | دالة |
| `فورمواليزير_فورمواليزير_هوست_خطأ` | `formualizer.FormualizerHostError` | دالة |
| `فورمواليزير_فيسيتور_فيسيت_كونترول` | `formualizer.visitor.VisitControl` | دالة |
| `فورمواليزير_فيسيتور_كوليكت_ريفيرينسيس` | `formualizer.visitor.collect_references` | دالة |
| `فورمواليزير_فيسيتور_كوليكت_فونكتيون_ناميس` | `formualizer.visitor.collect_function_names` | دالة |
| `فورمواليزير_فيسيتور_كوليكت_نوديس_حسب_نوع` | `formualizer.visitor.collect_nodes_by_type` | دالة |
| `فورمواليزير_فيسيتور_والك_است` | `formualizer.visitor.walk_ast` | دالة |
| `فورمواليزير_كالكولاتيون_ديفيريد` | `formualizer.CalculationDeferred` | دالة |
| `فورمواليزير_كلي_مين` | `formualizer.cli.main` | دالة |
| `فورمواليزير_نو_اكتيف_جوب_خطأ` | `formualizer.NoActiveJobError` | دالة |
| `فورمواليزير_يكسيل_يفالواتيون_خطأ` | `formualizer.ExcelEvaluationError` | دالة |
| `فورمواليزير_ينجين_بويسونيد_خطأ` | `formualizer.EnginePoisonedError` | دالة |
| `فورمواليزير_ينسبيكتيون_خطأ` | `formualizer.InspectionError` | دالة |
| `فورمواليزير_ينسبيكتيون_ريساورك_يكسهاوستيد_خطأ` | `formualizer.InspectionResourceExhaustedError` | دالة |
| `فورمواليزير_ينسبيكتيون_ريفيسيون_ميسماتش_خطأ` | `formualizer.InspectionRevisionMismatchError` | دالة |
| `فورمواليزير_ينفاليد_ينسبيكتيون_ادريس_خطأ` | `formualizer.InvalidInspectionAddressError` | دالة |
| `فورمواليزير_ينفاليد_ينسبيكتيون_خيارات_خطأ` | `formualizer.InvalidInspectionOptionsError` | دالة |
| `فورمواليزير_فيسيتور_TYPE_تشيكينج` | `formualizer.visitor.TYPE_CHECKING` | ثابت |
| `فورمواليزير_فيسيتور_فيسيت_كونترول_SKIP` | `formualizer.visitor.VisitControl.SKIP` | ثابت |
| `فورمواليزير_فيسيتور_فيسيت_كونترول_STOP` | `formualizer.visitor.VisitControl.STOP` | ثابت |
| `فورمواليزير_فيسيتور_فيسيت_كونترول_كونتينوي` | `formualizer.visitor.VisitControl.CONTINUE` | ثابت |
