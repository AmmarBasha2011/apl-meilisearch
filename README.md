# مكتبة meilisearch للغة APL

بحث ميلي. كلمات عربية للغة APL تلف حزمة Python الحقيقية `meilisearch`.

## التثبيت

```
عمار مكتبة تحميل meilisearch
```

أو من داخل مشروعك:

```apl
استورد meilisearch
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `meilisearch`، فلازم تكون متسطبة:

```
pip install meilisearch
```

## الكلمات اللي بتضيفها

**217 عنصراً عربياً** (الدوال: 207، الثوابت: 10).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ميلي_سيرش_إعداد_إعداد` | `meilisearch.config.Config` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير` | `meilisearch.task.TaskHandler` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير_احذف_تاسكس` | `meilisearch.task.TaskHandler.delete_tasks` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير_انتظار_فور_تاسك` | `meilisearch.task.TaskHandler.wait_for_task` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير_جلب_باتش` | `meilisearch.task.TaskHandler.get_batch` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير_جلب_باتشيس` | `meilisearch.task.TaskHandler.get_batches` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير_جلب_تاسك` | `meilisearch.task.TaskHandler.get_task` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير_جلب_تاسكس` | `meilisearch.task.TaskHandler.get_tasks` | دالة |
| `ميلي_سيرش_تاسك_تاسك_هاندلير_كانسيل_تاسكس` | `meilisearch.task.TaskHandler.cancel_tasks` | دالة |
| `ميلي_سيرش_فهرس_فهرس` | `meilisearch.index.Index` | دالة |
| `ميلي_سيرش_فهرس_فهرس_أضف_دوكومينتس` | `meilisearch.index.Index.add_documents` | دالة |
| `ميلي_سيرش_فهرس_فهرس_أضف_دوكومينتس_جسون` | `meilisearch.index.Index.add_documents_json` | دالة |
| `ميلي_سيرش_فهرس_فهرس_أضف_دوكومينتس_راو` | `meilisearch.index.Index.add_documents_raw` | دالة |
| `ميلي_سيرش_فهرس_فهرس_أضف_دوكومينتس_كسف` | `meilisearch.index.Index.add_documents_csv` | دالة |
| `ميلي_سيرش_فهرس_فهرس_أضف_دوكومينتس_ندجسون` | `meilisearch.index.Index.add_documents_ndjson` | دالة |
| `ميلي_سيرش_فهرس_فهرس_أضف_دوكومينتس_ين_باتشيس` | `meilisearch.index.Index.add_documents_in_batches` | دالة |
| `ميلي_سيرش_فهرس_فهرس_إنشاء` | `meilisearch.index.Index.create` | دالة |
| `ميلي_سيرش_فهرس_فهرس_احذف` | `meilisearch.index.Index.delete` | دالة |
| `ميلي_سيرش_فهرس_فهرس_احذف_دوكومينت` | `meilisearch.index.Index.delete_document` | دالة |
| `ميلي_سيرش_فهرس_فهرس_احذف_دوكومينتس` | `meilisearch.index.Index.delete_documents` | دالة |
| `ميلي_سيرش_فهرس_فهرس_احذف_كل_دوكومينتس` | `meilisearch.index.Index.delete_all_documents` | دالة |
| `ميلي_سيرش_فهرس_فهرس_انتظار_فور_تاسك` | `meilisearch.index.Index.wait_for_task` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_إحصاءات` | `meilisearch.index.Index.get_stats` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_إيقاف_كلمات` | `meilisearch.index.Index.get_stop_words` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_باجيناتيون_سيتينجس` | `meilisearch.index.Index.get_pagination_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_بروكسيميتي_بريسيسيون` | `meilisearch.index.Index.get_proximity_precision` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_بريفيكس_سيرتش` | `meilisearch.index.Index.get_prefix_search` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_بريماري_مفتاح` | `meilisearch.index.Index.get_primary_key` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_تاسك` | `meilisearch.index.Index.get_task` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_تاسكس` | `meilisearch.index.Index.get_tasks` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_تيبو_توليرانك` | `meilisearch.index.Index.get_typo_tolerance` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_دوكومينت` | `meilisearch.index.Index.get_document` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_دوكومينتس` | `meilisearch.index.Index.get_documents` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_ديسبليد_اتريبوتيس` | `meilisearch.index.Index.get_displayed_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_ديكتيوناري` | `meilisearch.index.Index.get_dictionary` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_رانكينج_روليس` | `meilisearch.index.Index.get_ranking_rules` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_سورتابل_اتريبوتيس` | `meilisearch.index.Index.get_sortable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_سيباراتور_توكينس` | `meilisearch.index.Index.get_separator_tokens` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_سيتينجس` | `meilisearch.index.Index.get_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_سيرتش_كوتوف_مس` | `meilisearch.index.Index.get_search_cutoff_ms` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_سيرتشابل_اتريبوتيس` | `meilisearch.index.Index.get_searchable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_سيميلار_دوكومينتس` | `meilisearch.index.Index.get_similar_documents` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_سينونيمس` | `meilisearch.index.Index.get_synonyms` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_فاسيت_سيرتش_سيتينجس` | `meilisearch.index.Index.get_facet_search_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_فاسيتينج_سيتينجس` | `meilisearch.index.Index.get_faceting_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_فوريجن_مفاتيح` | `meilisearch.index.Index.get_foreign_keys` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_فيلتيرابل_اتريبوتيس` | `meilisearch.index.Index.get_filterable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_فيلدس` | `meilisearch.index.Index.get_fields` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_لوكاليزيد_اتريبوتيس` | `meilisearch.index.Index.get_localized_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_مميز_اتريبوت` | `meilisearch.index.Index.get_distinct_attribute` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_نون_سيباراتور_توكينس` | `meilisearch.index.Index.get_non_separator_tokens` | دالة |
| `ميلي_سيرش_فهرس_فهرس_جلب_يمبيديرس` | `meilisearch.index.Index.get_embedders` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث` | `meilisearch.index.Index.update` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_إيقاف_كلمات` | `meilisearch.index.Index.update_stop_words` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_باجيناتيون_سيتينجس` | `meilisearch.index.Index.update_pagination_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_بروكسيميتي_بريسيسيون` | `meilisearch.index.Index.update_proximity_precision` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_بريفيكس_سيرتش` | `meilisearch.index.Index.update_prefix_search` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_تيبو_توليرانك` | `meilisearch.index.Index.update_typo_tolerance` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_دوكومينتس` | `meilisearch.index.Index.update_documents` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_دوكومينتس_جسون` | `meilisearch.index.Index.update_documents_json` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_دوكومينتس_راو` | `meilisearch.index.Index.update_documents_raw` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_دوكومينتس_كسف` | `meilisearch.index.Index.update_documents_csv` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_دوكومينتس_ندجسون` | `meilisearch.index.Index.update_documents_ndjson` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_دوكومينتس_ين_باتشيس` | `meilisearch.index.Index.update_documents_in_batches` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_ديسبليد_اتريبوتيس` | `meilisearch.index.Index.update_displayed_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_ديكتيوناري` | `meilisearch.index.Index.update_dictionary` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_رانكينج_روليس` | `meilisearch.index.Index.update_ranking_rules` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_سورتابل_اتريبوتيس` | `meilisearch.index.Index.update_sortable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_سيباراتور_توكينس` | `meilisearch.index.Index.update_separator_tokens` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_سيتينجس` | `meilisearch.index.Index.update_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_سيرتش_كوتوف_مس` | `meilisearch.index.Index.update_search_cutoff_ms` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_سيرتشابل_اتريبوتيس` | `meilisearch.index.Index.update_searchable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_سينونيمس` | `meilisearch.index.Index.update_synonyms` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_فاسيت_سيرتش_سيتينجس` | `meilisearch.index.Index.update_facet_search_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_فاسيتينج_سيتينجس` | `meilisearch.index.Index.update_faceting_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_فوريجن_مفاتيح` | `meilisearch.index.Index.update_foreign_keys` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_فيلتيرابل_اتريبوتيس` | `meilisearch.index.Index.update_filterable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_لوكاليزيد_اتريبوتيس` | `meilisearch.index.Index.update_localized_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_مميز_اتريبوت` | `meilisearch.index.Index.update_distinct_attribute` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_نون_سيباراتور_توكينس` | `meilisearch.index.Index.update_non_separator_tokens` | دالة |
| `ميلي_سيرش_فهرس_فهرس_حدّث_يمبيديرس` | `meilisearch.index.Index.update_embedders` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_إيقاف_كلمات` | `meilisearch.index.Index.reset_stop_words` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_باجيناتيون_سيتينجس` | `meilisearch.index.Index.reset_pagination_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_بروكسيميتي_بريسيسيون` | `meilisearch.index.Index.reset_proximity_precision` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_بريفيكس_سيرتش` | `meilisearch.index.Index.reset_prefix_search` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_تيبو_توليرانك` | `meilisearch.index.Index.reset_typo_tolerance` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_ديسبليد_اتريبوتيس` | `meilisearch.index.Index.reset_displayed_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_ديكتيوناري` | `meilisearch.index.Index.reset_dictionary` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_رانكينج_روليس` | `meilisearch.index.Index.reset_ranking_rules` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_سورتابل_اتريبوتيس` | `meilisearch.index.Index.reset_sortable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_سيباراتور_توكينس` | `meilisearch.index.Index.reset_separator_tokens` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_سيتينجس` | `meilisearch.index.Index.reset_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_سيرتش_كوتوف_مس` | `meilisearch.index.Index.reset_search_cutoff_ms` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_سيرتشابل_اتريبوتيس` | `meilisearch.index.Index.reset_searchable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_سينونيمس` | `meilisearch.index.Index.reset_synonyms` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_فاسيت_سيرتش_سيتينجس` | `meilisearch.index.Index.reset_facet_search_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_فاسيتينج_سيتينجس` | `meilisearch.index.Index.reset_faceting_settings` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_فوريجن_مفاتيح` | `meilisearch.index.Index.reset_foreign_keys` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_فيلتيرابل_اتريبوتيس` | `meilisearch.index.Index.reset_filterable_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_لوكاليزيد_اتريبوتيس` | `meilisearch.index.Index.reset_localized_attributes` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_مميز_اتريبوت` | `meilisearch.index.Index.reset_distinct_attribute` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_نون_سيباراتور_توكينس` | `meilisearch.index.Index.reset_non_separator_tokens` | دالة |
| `ميلي_سيرش_فهرس_فهرس_ريسيت_يمبيديرس` | `meilisearch.index.Index.reset_embedders` | دالة |
| `ميلي_سيرش_فهرس_فهرس_سيرتش` | `meilisearch.index.Index.search` | دالة |
| `ميلي_سيرش_فهرس_فهرس_فاسيت_سيرتش` | `meilisearch.index.Index.facet_search` | دالة |
| `ميلي_سيرش_فهرس_فهرس_فيتش_معلومات` | `meilisearch.index.Index.fetch_info` | دالة |
| `ميلي_سيرش_فهرس_فهرس_كومباكت` | `meilisearch.index.Index.compact` | دالة |
| `ميلي_سيرش_فيرسيون_كواليفيد_فيرسيون` | `meilisearch.version.qualified_version` | دالة |
| `ميلي_سيرش_كلينت_كلينت` | `meilisearch.client.Client` | دالة |
| `ميلي_سيرش_كلينت_كلينت_أضف_ور_حدّث_نيتوركس` | `meilisearch.client.Client.add_or_update_networks` | دالة |
| `ميلي_سيرش_كلينت_كلينت_إنشاء_تشات_كومبليتيون` | `meilisearch.client.Client.create_chat_completion` | دالة |
| `ميلي_سيرش_كلينت_كلينت_إنشاء_سنابشوت` | `meilisearch.client.Client.create_snapshot` | دالة |
| `ميلي_سيرش_كلينت_كلينت_إنشاء_فرّغ` | `meilisearch.client.Client.create_dump` | دالة |
| `ميلي_سيرش_كلينت_كلينت_إنشاء_فهرس` | `meilisearch.client.Client.create_index` | دالة |
| `ميلي_سيرش_كلينت_كلينت_إنشاء_مفتاح` | `meilisearch.client.Client.create_key` | دالة |
| `ميلي_سيرش_كلينت_كلينت_إنشاء_ويبهوك` | `meilisearch.client.Client.create_webhook` | دالة |
| `ميلي_سيرش_كلينت_كلينت_احذف_تاسكس` | `meilisearch.client.Client.delete_tasks` | دالة |
| `ميلي_سيرش_كلينت_كلينت_احذف_ديناميك_سيرتش_رول` | `meilisearch.client.Client.delete_dynamic_search_rule` | دالة |
| `ميلي_سيرش_كلينت_كلينت_احذف_فهرس` | `meilisearch.client.Client.delete_index` | دالة |
| `ميلي_سيرش_كلينت_كلينت_احذف_مفتاح` | `meilisearch.client.Client.delete_key` | دالة |
| `ميلي_سيرش_كلينت_كلينت_احذف_ويبهوك` | `meilisearch.client.Client.delete_webhook` | دالة |
| `ميلي_سيرش_كلينت_كلينت_انتظار_فور_تاسك` | `meilisearch.client.Client.wait_for_task` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_باتش` | `meilisearch.client.Client.get_batch` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_باتشيس` | `meilisearch.client.Client.get_batches` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_تاسك` | `meilisearch.client.Client.get_task` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_تاسكس` | `meilisearch.client.Client.get_tasks` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_تشات_وركسباسيس` | `meilisearch.client.Client.get_chat_workspaces` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_تشات_وركسباك_سيتينجس` | `meilisearch.client.Client.get_chat_workspace_settings` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_ديناميك_سيرتش_رول` | `meilisearch.client.Client.get_dynamic_search_rule` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_ديناميك_سيرتش_روليس` | `meilisearch.client.Client.get_dynamic_search_rules` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_راو_فهرس` | `meilisearch.client.Client.get_raw_index` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_راو_ينديكسيس` | `meilisearch.client.Client.get_raw_indexes` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_فهرس` | `meilisearch.client.Client.get_index` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_فيرسيون` | `meilisearch.client.Client.get_version` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_كل_إحصاءات` | `meilisearch.client.Client.get_all_stats` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_كل_نيتوركس` | `meilisearch.client.Client.get_all_networks` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_مفاتيح` | `meilisearch.client.Client.get_keys` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_مفتاح` | `meilisearch.client.Client.get_key` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_ويبهوك` | `meilisearch.client.Client.get_webhook` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_ويبهوكس` | `meilisearch.client.Client.get_webhooks` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_يكسبيريمينتال_فيتوريس` | `meilisearch.client.Client.get_experimental_features` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جلب_ينديكسيس` | `meilisearch.client.Client.get_indexes` | دالة |
| `ميلي_سيرش_كلينت_كلينت_جينيرات_تينانت_توكين` | `meilisearch.client.Client.generate_tenant_token` | دالة |
| `ميلي_سيرش_كلينت_كلينت_حدّث_تشات_وركسباك_سيتينجس` | `meilisearch.client.Client.update_chat_workspace_settings` | دالة |
| `ميلي_سيرش_كلينت_كلينت_حدّث_دوكومينتس_حسب_فونكتيون` | `meilisearch.client.Client.update_documents_by_function` | دالة |
| `ميلي_سيرش_كلينت_كلينت_حدّث_ديناميك_سيرتش_رول` | `meilisearch.client.Client.update_dynamic_search_rule` | دالة |
| `ميلي_سيرش_كلينت_كلينت_حدّث_مفتاح` | `meilisearch.client.Client.update_key` | دالة |
| `ميلي_سيرش_كلينت_كلينت_حدّث_ويبهوك` | `meilisearch.client.Client.update_webhook` | دالة |
| `ميلي_سيرش_كلينت_كلينت_حدّث_يكسبيريمينتال_فيتوريس` | `meilisearch.client.Client.update_experimental_features` | دالة |
| `ميلي_سيرش_كلينت_كلينت_ريندير_تيمبلات` | `meilisearch.client.Client.render_template` | دالة |
| `ميلي_سيرش_كلينت_كلينت_سواب_ينديكسيس` | `meilisearch.client.Client.swap_indexes` | دالة |
| `ميلي_سيرش_كلينت_كلينت_فهرس` | `meilisearch.client.Client.index` | دالة |
| `ميلي_سيرش_كلينت_كلينت_فيرسيون` | `meilisearch.client.Client.version` | دالة |
| `ميلي_سيرش_كلينت_كلينت_كانسيل_تاسكس` | `meilisearch.client.Client.cancel_tasks` | دالة |
| `ميلي_سيرش_كلينت_كلينت_مولتي_سيرتش` | `meilisearch.client.Client.multi_search` | دالة |
| `ميلي_سيرش_كلينت_كلينت_هل_هيلثي` | `meilisearch.client.Client.is_healthy` | دالة |
| `ميلي_سيرش_كلينت_كلينت_هيلث` | `meilisearch.client.Client.health` | دالة |
| `ميلي_سيرش_كلينت_كلينت_يكسبورت` | `meilisearch.client.Client.export` | دالة |
| `ميلي_سيرش_موديلس_تاسك_باتش` | `meilisearch.models.task.Batch` | دالة |
| `ميلي_سيرش_موديلس_تاسك_باتش_ريسولتس` | `meilisearch.models.task.BatchResults` | دالة |
| `ميلي_سيرش_موديلس_تاسك_باتش_فاليدات_ستارتيد_عند` | `meilisearch.models.task.Batch.validate_started_at` | دالة |
| `ميلي_سيرش_موديلس_تاسك_باتش_فاليدات_فينيشيد_عند` | `meilisearch.models.task.Batch.validate_finished_at` | دالة |
| `ميلي_سيرش_موديلس_تاسك_تاسك` | `meilisearch.models.task.Task` | دالة |
| `ميلي_سيرش_موديلس_تاسك_تاسك_ريسولتس` | `meilisearch.models.task.TaskResults` | دالة |
| `ميلي_سيرش_موديلس_تاسك_تاسك_فاليدات_ستارتيد_عند` | `meilisearch.models.task.Task.validate_started_at` | دالة |
| `ميلي_سيرش_موديلس_تاسك_تاسك_فاليدات_فينيشيد_عند` | `meilisearch.models.task.Task.validate_finished_at` | دالة |
| `ميلي_سيرش_موديلس_تاسك_تاسك_فاليدات_ينكويويد_عند` | `meilisearch.models.task.Task.validate_enqueued_at` | دالة |
| `ميلي_سيرش_موديلس_تاسك_تاسك_معلومات` | `meilisearch.models.task.TaskInfo` | دالة |
| `ميلي_سيرش_موديلس_تاسك_تاسك_معلومات_فاليدات_ينكويويد_عند` | `meilisearch.models.task.TaskInfo.validate_enqueued_at` | دالة |
| `ميلي_سيرش_موديلس_دوكومينت_دوكومينت` | `meilisearch.models.document.Document` | دالة |
| `ميلي_سيرش_موديلس_دوكومينت_دوكومينتس_ريسولتس` | `meilisearch.models.document.DocumentsResults` | دالة |
| `ميلي_سيرش_موديلس_دوكومينت_فيلدس_ريسولتس` | `meilisearch.models.document.FieldsResults` | دالة |
| `ميلي_سيرش_موديلس_سيرتش_رول_سيرتش_رول` | `meilisearch.models.search_rule.SearchRule` | دالة |
| `ميلي_سيرش_موديلس_سيرتش_رول_سيرتش_روليس_ريسولتس` | `meilisearch.models.search_rule.SearchRulesResults` | دالة |
| `ميلي_سيرش_موديلس_فهرس_أدنى_كلمة_حجم_فور_تيبوس` | `meilisearch.models.index.MinWordSizeForTypos` | دالة |
| `ميلي_سيرش_موديلس_فهرس_باجيناتيون` | `meilisearch.models.index.Pagination` | دالة |
| `ميلي_سيرش_موديلس_فهرس_بروكسيميتي_بريسيسيون` | `meilisearch.models.index.ProximityPrecision` | دالة |
| `ميلي_سيرش_موديلس_فهرس_بريفيكس_سيرتش` | `meilisearch.models.index.PrefixSearch` | دالة |
| `ميلي_سيرش_موديلس_فهرس_تيبو_توليرانك` | `meilisearch.models.index.TypoTolerance` | دالة |
| `ميلي_سيرش_موديلس_فهرس_حجم_فورمات` | `meilisearch.models.index.SizeFormat` | دالة |
| `ميلي_سيرش_موديلس_فهرس_فاسيتينج` | `meilisearch.models.index.Faceting` | دالة |
| `ميلي_سيرش_موديلس_فهرس_فهرس_إحصاءات` | `meilisearch.models.index.IndexStats` | دالة |
| `ميلي_سيرش_موديلس_فهرس_فهرس_إحصاءات_بويلد_فيلد_ديستريبوتيون` | `meilisearch.models.index.IndexStats.build_field_distribution` | دالة |
| `ميلي_سيرش_موديلس_فهرس_فيلد_ديستريبوتيون` | `meilisearch.models.index.FieldDistribution` | دالة |
| `ميلي_سيرش_موديلس_فهرس_لوكاليزيد_اتريبوتيس` | `meilisearch.models.index.LocalizedAttributes` | دالة |
| `ميلي_سيرش_موديلس_فهرس_يمبيدير_ديستريبوتيون` | `meilisearch.models.index.EmbedderDistribution` | دالة |
| `ميلي_سيرش_موديلس_مفتاح_مفاتيح_ريسولتس` | `meilisearch.models.key.KeysResults` | دالة |
| `ميلي_سيرش_موديلس_مفتاح_مفتاح` | `meilisearch.models.key.Key` | دالة |
| `ميلي_سيرش_موديلس_مفتاح_مفتاح_حدّث` | `meilisearch.models.key.KeyUpdate` | دالة |
| `ميلي_سيرش_موديلس_مفتاح_مفتاح_فاليدات_كريتيد_عند` | `meilisearch.models.key.Key.validate_created_at` | دالة |
| `ميلي_سيرش_موديلس_مفتاح_مفتاح_فاليدات_وبداتيد_عند` | `meilisearch.models.key.Key.validate_updated_at` | دالة |
| `ميلي_سيرش_موديلس_ويبهوك_ويبهوك` | `meilisearch.models.webhook.Webhook` | دالة |
| `ميلي_سيرش_موديلس_ويبهوك_ويبهوكس_ريسولتس` | `meilisearch.models.webhook.WebhooksResults` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_افتح_ي_يمبيدير` | `meilisearch.models.embedders.OpenAiEmbedder` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_بولينج_نوع` | `meilisearch.models.embedders.PoolingType` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_ديستريبوتيون` | `meilisearch.models.embedders.Distribution` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_ريست_يمبيدير` | `meilisearch.models.embedders.RestEmbedder` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_كومبوسيت_يمبيدير` | `meilisearch.models.embedders.CompositeEmbedder` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_هوجينج_فاك_يمبيدير` | `meilisearch.models.embedders.HuggingFaceEmbedder` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_وسير_بروفيديد_يمبيدير` | `meilisearch.models.embedders.UserProvidedEmbedder` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_ولاما_يمبيدير` | `meilisearch.models.embedders.OllamaEmbedder` | دالة |
| `ميلي_سيرش_موديلس_يمبيديرس_يمبيديرس` | `meilisearch.models.embedders.Embedders` | دالة |
| `ميلي_سيرش_يرورس_فيرسيون_خطأ_هينت_ميساج` | `meilisearch.errors.version_error_hint_message` | دالة |
| `ميلي_سيرش_يرورس_ميليسيرتش_ابي_خطأ` | `meilisearch.errors.MeilisearchApiError` | دالة |
| `ميلي_سيرش_يرورس_ميليسيرتش_خطأ` | `meilisearch.errors.MeilisearchError` | دالة |
| `ميلي_سيرش_يرورس_ميليسيرتش_كومونيكاتيون_خطأ` | `meilisearch.errors.MeilisearchCommunicationError` | دالة |
| `ميلي_سيرش_يرورس_ميليسيرتش_مهلة_خطأ` | `meilisearch.errors.MeilisearchTimeoutError` | دالة |
| `ميلي_سيرش_فهرس_TYPE_تشيكينج` | `meilisearch.index.TYPE_CHECKING` | ثابت |
| `ميلي_سيرش_موديلس_فهرس_بروكسيميتي_بريسيسيون_BY_WORD` | `meilisearch.models.index.ProximityPrecision.BY_WORD` | ثابت |
| `ميلي_سيرش_موديلس_فهرس_بروكسيميتي_بريسيسيون_BY_اتريبوت` | `meilisearch.models.index.ProximityPrecision.BY_ATTRIBUTE` | ثابت |
| `ميلي_سيرش_موديلس_فهرس_بريفيكس_سيرتش_ديسابليد` | `meilisearch.models.index.PrefixSearch.DISABLED` | ثابت |
| `ميلي_سيرش_موديلس_فهرس_بريفيكس_سيرتش_ينديكسينج_TIME` | `meilisearch.models.index.PrefixSearch.INDEXING_TIME` | ثابت |
| `ميلي_سيرش_موديلس_فهرس_حجم_فورمات_HUMAN` | `meilisearch.models.index.SizeFormat.HUMAN` | ثابت |
| `ميلي_سيرش_موديلس_فهرس_حجم_فورمات_RAW` | `meilisearch.models.index.SizeFormat.RAW` | ثابت |
| `ميلي_سيرش_موديلس_يمبيديرس_بولينج_نوع_FORCE_CLS` | `meilisearch.models.embedders.PoolingType.FORCE_CLS` | ثابت |
| `ميلي_سيرش_موديلس_يمبيديرس_بولينج_نوع_FORCE_MEAN` | `meilisearch.models.embedders.PoolingType.FORCE_MEAN` | ثابت |
| `ميلي_سيرش_موديلس_يمبيديرس_بولينج_نوع_USE_MODEL` | `meilisearch.models.embedders.PoolingType.USE_MODEL` | ثابت |
