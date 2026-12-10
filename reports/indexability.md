# Indexability Audit

- Site: `https://windijarto.com`
- Date: 2026-12-10
- Near-duplicate cutoff: 0.75
- Scope: tracked `.html` files (repo is source of truth)

## Summary

| Metric | Count |
|---|---:|
| Pages | 47 |
| WORTHY | 42 |
| FIX-FIRST | 3 |
| NOT-INDEXABLE | 2 |
| Hard failures | 2 |

## Per-page

| URL | Score | Verdict | Failing checks |
|---|---:|---|---|
| `/` | 94 | WORTHY | sitemap |
| `/blog/` | 82 | WORTHY | sitemap, word_count, title, meta_description |
| `/client/` | 90 | WORTHY | sitemap, title |
| `/consulting/` | 94 | WORTHY | sitemap |
| `/consulting/business/` | 94 | WORTHY | sitemap |
| `/consulting/business/management/` | 94 | WORTHY | sitemap |
| `/consulting/business/roadmap/` | 94 | WORTHY | sitemap |
| `/consulting/business/roadmap/branding/` | 94 | WORTHY | sitemap |
| `/consulting/business/roadmap/governance/` | 94 | WORTHY | sitemap |
| `/consulting/business/roadmap/human/` | 94 | WORTHY | sitemap |
| `/consulting/business/roadmap/information/` | 94 | WORTHY | sitemap |
| `/consulting/business/roadmap/infrastructures/` | 90 | WORTHY | sitemap, title |
| `/consulting/business/roadmap/organization/` | 90 | WORTHY | sitemap, title |
| `/consulting/business/roadmap/stakeholder/` | 94 | WORTHY | sitemap |
| `/consulting/business/study/` | 94 | WORTHY | sitemap |
| `/consulting/corporate-financial/` | 78 | FIX-FIRST | sitemap, indegree, click_depth |
| `/consulting/corporate-financial/feasibility/` | 90 | WORTHY | sitemap, title |
| `/consulting/corporate-financial/valuation/` | 94 | WORTHY | sitemap |
| `/consulting/corporate-research/` | 94 | WORTHY | sitemap |
| `/consulting/corporate/` | 94 | WORTHY | sitemap |
| `/consulting/corporate/rjmp/` | 90 | WORTHY | sitemap, title |
| `/consulting/corporate/rjpp/` | 94 | WORTHY | sitemap |
| `/consulting/corporate/rkap/` | 90 | WORTHY | sitemap, title |
| `/consulting/human-resource/` | 94 | WORTHY | sitemap |
| `/consulting/human-resource/compensation/` | 94 | WORTHY | sitemap |
| `/consulting/human-resource/grading-kpi/` | 90 | WORTHY | sitemap, title |
| `/consulting/human-resource/manpower/` | 94 | WORTHY | sitemap |
| `/consulting/information-system/` | 94 | WORTHY | sitemap |
| `/consulting/information-system/adoption/` | 90 | WORTHY | sitemap, title |
| `/consulting/information-system/governance/` | 94 | WORTHY | sitemap |
| `/consulting/information-system/jasa-penyusunan-data-architecture/` | 78 | FIX-FIRST | sitemap, indegree, click_depth |
| `/consulting/information-system/sisp/` | 90 | WORTHY | sitemap, title |
| `/kontak/` | 94 | WORTHY | sitemap |
| `/letter/` | 90 | WORTHY | sitemap, title |
| `/partner/` | 94 | WORTHY | sitemap |
| `/portfolio/` | 94 | WORTHY | sitemap |
| `/prevention/` | 75 | FIX-FIRST | sitemap, indegree, click_depth, meta_description |
| `/project-collaboration/` | 94 | WORTHY | sitemap |
| `/subscribe/` | 94 | WORTHY | sitemap |
| `/teaching/` | 94 | WORTHY | sitemap |
| `/team/` | 94 | WORTHY | sitemap |
| `/team/andry/` | 91 | WORTHY | sitemap, meta_description |
| `/team/maryono/` | 91 | WORTHY | sitemap, meta_description |
| `/team/rooswanti/` | 87 | WORTHY | sitemap, title, meta_description |
| `/team/windijarto/` | 91 | WORTHY | sitemap, meta_description |
| `/wp-content/uploads/wp-file-manager-pro/fm_backup/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
| `/wp-content/uploads/wpforms/cache/` | 52 | NOT-INDEXABLE | canonical, sitemap, indegree, click_depth, word_count, title, meta_description, structured_data |
