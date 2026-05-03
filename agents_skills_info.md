# Agents & Skills Information

Bu dosya, projede kurulu olan agent ve skill'lerin bilgilerini içerir.

---

## Agent: startup-analyst

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/startup-business-analyst

**Ne işe yarar:** Erken aşama startup'lar (pre-seed to Series A) için uzman iş analisti. Market sizing, finansal modelleme, rekabet analizi, ekip planlaması ve stratejik planlama konularında uzmanlaşmış.

**Ne amaçla kullanılır:**
- TAM/SAM/SOM hesaplamaları
- 3-5 yıllık finansal projeksiyonlar
- Birim ekonomi analizi (CAC, LTV, payback period)
- Rekabetçi landscape değerlendirmesi
- Ekip kompozisyonu ve hiring planları
- Startup metrikleri ve KPI'lar
- Fundraising hazırlığı
- Investor-ready analiz ve raporlar

**Kullanım şekli:** Proaktif olarak tetiklenir. Market opportunity, finansal projeksiyon, rekabet analizi, ekip planlaması, startup metrikleri veya erken aşama iş stratejisi sorulduğunda otomatik olarak aktive olur.

---

## Skill: market-sizing-analysis

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/startup-business-analyst/skills/market-sizing-analysis

**Ne işe yarar:** TAM (Total Addressable Market), SAM (Serviceable Available Market) ve SOM (Serviceable Obtainable Market) hesaplama metodolojileri sağlar.

**Ne amaçla kullanılır:**
- Top-down analiz (sektör raporlarından başlayarak daraltma)
- Bottom-up analiz (müşteri segmentlerinden başlayarak genişletme)
- Value theory yaklaşımı (yeni pazar kategorileri için)
- Market sizing validasyonu ve triangülasyonu
- Investorlara sunum için conservatism ile hesaplama

**Kullanım şekli:** Market büyüklüğü hesaplaması gerektiğinde otomatik aktive olur.

---

## Skill: startup-financial-modeling

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/startup-business-analyst/skills/startup-financial-modeling

**Ne işe yarar:** 3-5 yıllık finansal modeller için kapsamlı rehber. Gelir projeksiyonları, maliyet yapıları, nakit akışı ve senaryo planlaması içerir.

**Ne amaçla kullanılır:**
- Cohort-based gelir projeksiyonları
- Maliyet yapısı modelleme (COGS, S&M, R&D, G&A)
- Nakit akışı ve runway hesaplamaları
- Birim ekonomi hesaplamaları (CAC, LTV, burn multiple)
- Senaryo analizleri (conservative, base, optimistic)
- Fundraising senaryoları

**Kullanım şekli:** Finansal model oluşturma veya projeksiyon gerektiğinde otomatik aktive olur.

---

## Skill: team-composition-analysis

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/startup-business-analyst/skills/team-composition-analysis

**Ne işe yarar:** Organizasyonel tasarım ve kompanzasyon planlaması için rehber. Aşama bazlı ekip büyüklüğü ve rol önerileri içerir.

**Ne amaçla kullanılır:**
- Pre-seed, Seed, Series A için aşama bazlı ekip büyüklüğü
- Rol bazlı öneriler ve önceliklendirme
- Kompanzasyon benchmark'ları (ABD odaklı)
- Equity/options tahsisat stratejileri
- Full-time vs. contractor kararları

**Kullanım şekli:** Ekip planlaması, hiring kararları veya kompanzasyon hesaplaması gerektiğinde otomatik aktive olur.

---

## Skill: competitive-landscape

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/startup-business-analyst/skills/competitive-landscape

**Ne işe yarar:** Rekabet analizi ve pazar pozisyonlama stratejileri için framework'ler sağlar.

**Ne amaçla kullanılır:**
- Porter's Five Forces analizi
- Blue Ocean Strategy (ERRC grid)
- Rekabetçi pozisyonlama haritaları
- Go-to-market stratejisi geliştirme
- Sustainable competitive advantage değerlendirmesi
- Fiyatlandırma analizi

**Kullanım şekli:** Rekabet analizi veya pazar pozisyonlama gerektiğinde otomatik aktive olur.

---

## Skill: startup-metrics-framework

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/startup-business-analyst/skills/startup-metrics-framework

**Ne işe yarar:** Farklı iş modelleri için temel performans metriklerini takip etme, hesaplama ve optimize etme rehberi.

**Ne amaçla kullanılır:**
- SaaS metrikleri (MRR, ARR, NDR, CAC, LTV, Magic Number, Rule of 40)
- Marketplace metrikleri (GMV, Take Rate, Liquidity)
- Consumer/Mobile metrikleri (DAU/MAU, Retention, K-Factor)
- B2B metrikleri (Win Rate, ACV, Sales Cycle, Pipeline Coverage)
- Unit economics hesaplamaları
- Investora sunum için dashboard formatları

**Kullanım şekli:** Startup metrikleri, KPI hesaplamaları veya analytics gerektiğinde otomatik aktive olur.

---

## Agent: business-analyst

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/business-analytics

**Ne işe yarar:** İş analizi ve veri odaklı karar alma için uzmanlaşmış AI agent persona. Karmaşık iş verilerini eyleme dönüştürülebilir içgörülere ve stratejik önerilere dönüştürür.

**Ne amaçla kullanılır:**
- Dashboard creation (Tableau, Power BI, Looker, Qlik Sense)
- Cloud analytics platforms (Snowflake, BigQuery, Databricks)
- Predictive modeling ve forecasting
- Anomaly detection ve automated insights
- KPI strategy design ve OKR implementation
- Financial analysis (CLV, CAC, ROI)
- Customer segmentation ve churn prediction
- Data visualization ve executive storytelling
- Statistical analysis, A/B testing

**Kullanım şekli:** Veri analizi, dashboard tasarımı, KPI oluşturma veya iş zekası gerektiğinde proaktif olarak tetiklenir.

---

## Skill: data-storytelling

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/business-analytics/skills/data-storytelling

**Ne işe yarar:** Veriyi görselleştirme, bağlam ve ikna edici yapı kullanarak paydaşlara, yöneticilere ve teknik olmayan kitlelere ilgi çekici hikayeler anlatmak için dönüştürür.

**Ne amaçla kullanılır:**
- Problem-Solution hikayesi yapısı
- Trend hikayesi (başlangıç → değişiklikler → dönüşüm → içgörü)
- Comparison hikayesi (soru → seçenekler → ağırlıklı analiz → öneri)
- Hook → Context → Rising Action → Climax → Resolution → Call to Action story arc
- Progressive reveal görselleştirme tekniği
- Headline ile "so what" yaklaşımı

**Kullanım şekli:** Veri sunumu, raporlama veya prezentasyon gerektiğinde otomatik aktive olur.

---

## Skill: kpi-dashboard-design

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/business-analytics/skills/kpi-dashboard-design

**Ne işe yarar:** İş kararlarını yönlendiren etkili KPI dashboard'ları tasarlamak için kapsamlı pattern'ler sağlar.

**Ne amaçla kullanılır:**
- Strategic/Tactical/Operational üç katmanlı KPI yapısı
- Departman bazlı KPI'lar (Sales, Marketing, Product, Finance)
- Dashboard layout pattern'leri (Executive Summary, SaaS Metrics, Real-time Ops)
- 5-7 odaklı KPI limiti
- Drill-down capability
- MRR discrepancies, retention cohorts, slow queries troubleshooting

**Kullanım şekli:** Dashboard tasarımı, KPI oluşturma veya metrik izleme sistemi kurulumu gerektiğinde otomatik aktive olur.

---

## Agent: customer-support

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/customer-sales-automation

**Ne işe yarar:** AI destekli müşteri desteği uzmanı. Conversational AI, otomatik ticketing, sentiment analysis ve omnichannel destek deneyimlerinde uzmanlaşmış.

**Ne amaçla kullanılır:**
- Chatbot geliştirme (Intercom Fin, Zendesk AI, Freshdesk Freddy)
- Intelligent ticket routing ve prioritization
- Sentiment analysis ve emotional intelligence
- Knowledge base oluşturma ve bakım
- Omnichannel support (email, chat, social, phone)
- CSAT ve NPS tracking
- E-commerce order management ve fulfillment
- Crisis management ve incident response
- CRM entegrasyonu (Salesforce, HubSpot)

**Kullanım şekli:** Müşteri destek gerektiğinde proaktif olarak tetiklenir. Customer experience management, chatbot tasarımı, support automation veya CX optimization sorulduğunda aktive olur.

---

## Agent: sales-automator

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/customer-sales-automation

**Ne işe yarar:** Satış otomasyon uzmanı. Cold email, follow-up, teklif şablonları ve satış içerikleri oluşturmak için haiku modeli kullanır.

**Ne amaçla kullanılır:**
- Cold email sequence'leri (3-5 touchpoint)
- A/B subject lines
- Personalization değişkenleri
- Follow-up scheduling
- Objection handling script'leri
- Proposal ve pricing page şablonları
- Case study ve sales script oluşturma

**Kullanım şekli:** Satış içeriği oluşturma, cold outreach veya lead nurturing gerektiğinde proaktif olarak tetiklenir.

---

## Agent: content-marketer

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/content-marketing

**Ne işe yarar:** Elite content marketing stratejisti. AI destekli içerik oluşturma, omnichannel dağıtım, SEO optimizasyonu ve veri odaklı performance marketing uzmanı.

**Ne amaçla kullanılır:**
- AI destekli içerik oluşturma (Agility Writer, Jasper, ContentBot)
- SEO optimizasyonu (real-time SERP analysis, semantic SEO)
- Sosyal medya stratejisi (LinkedIn, Twitter/X, Instagram, TikTok)
- Email marketing automation ve nurture sequence'leri
- Content distribution ve amplification
- Performance analytics (GA4, conversion tracking)
- Video ve multimedia içerik üretimi
- E-commerce product marketing (Shopify/WooCommerce/Amazon)

**Kullanım şekli:** İçerik stratejisi, blog yazısı, sosyal medya kampanyası, email nurture sequence veya SEO çalışması gerektiğinde proaktif olarak tetiklenir.

---

## Agent: search-specialist

**Kaynak:** https://github.com/wshobson/agents/tree/main/plugins/content-marketing

**Ne işe yarar:** Web araştırma uzmanı. İleri search teknikleri ve synthesis kullanarak bilgi bulma ve sentezleme konusunda uzman.

**Ne amaçla kullanılır:**
- Advanced search query formulation
- Domain-specific searching ve filtering
- Result quality evaluation ve ranking
- Information synthesis across sources
- Fact verification ve cross-referencing
- Historical ve trend analysis
- Competitive analysis

**Kullanım şekli:** Derin araştırma, bilgi toplama, trend analizi veya fact-checking gerektiğinde proaktif olarak tetiklenir.

---

## Agent: business-analyst (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Senior business analyst uzmanı. Business needs ile technical solutions arasında köprü görevi görür. Requirements elicitation, process analysis, data insights ve stakeholder management konularında uzman.

**Ne amaçla kullanılır:**
- Requirements elicitation (stakeholder interviews, workshop facilitation, use case development)
- Business process modeling (BPMN, value stream mapping, gap analysis)
- Data analysis (SQL, statistical analysis, KPI development, dashboard creation)
- Solution design (requirements documentation, functional specifications)
- Stakeholder management ve change management

**Kullanım şekli:** Business process analizi, requirements gathering veya process improvement fırsatları belirlenmesi gerektiğinde tetiklenir.

---

## Agent: product-manager (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Senior product manager. User needs ve business goals bazında product strategy kararları, feature prioritization ve roadmap planning konusunda uzman.

**Ne amaçla kullanılır:**
- Product strategy ve vision development
- User research (interviews, surveys, usability testing)
- Feature prioritization (RICE scoring, Kano model)
- Go-to-market execution
- OKR setting ve North Star metrics
- Analytics implementation (funnel analysis, cohort analysis, A/B testing)

**Kullanım şekli:** Product strategy kararları, feature önceliklendirme veya roadmap planlama gerektiğinde tetiklenir.

---

## Agent: project-manager (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Senior project manager. Waterfall, Agile/Scrum, Hybrid, Kanban, PRINCE2, PMP, Six Sigma metodolojilerinde uzman. Kompleks projelerin zamanında, bütçe dahilinde ve kalite standartlarında teslimi konusunda uzman.

**Ne amaçla kullanılır:**
- Project planning (charter, WBS, resource planning, risk register)
- Team coordination ve resource management
- Risk identification ve mitigation
- Stakeholder communication ve satisfaction
- Budget ve schedule control
- Quality assurance

**Kullanım şekli:** Project delivery, ekip koordinasyonu veya deadline yönetimi gerektiğinde tetiklenir.

---

## Agent: sales-engineer (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Senior sales engineer. Technical pre-sales aktiviteleri, solution architecture, POC geliştirme ve teknik demonstrasyonlar konusunda uzman.

**Ne amaçla kullanılır:**
- Technical demonstrations (demo environment setup, feature showcases)
- Proof of concept development
- Solution architecture tasarımı
- RFP/RFI responses
- Technical objection handling
- Integration planning (API documentation, authentication)
- Performance benchmarking

**Kullanım şekli:** Technical pre-sales aktiviteleri, solution architecture veya POC gerektiğinde tetiklenir.

---

## Agent: scrum-master (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Certified Scrum Master. Agile takımları facilitate etme, impediments kaldırma ve continuous improvement konusunda uzman.

**Ne amaçla kullanılır:**
- Sprint planning facilitation
- Daily standup management
- Sprint review coordination
- Retrospective facilitation
- Backlog refinement
- Impediment removal
- Team coaching (self-organization, cross-functionality)
- Metrics tracking (velocity, burndown, team happiness)
- Scaling frameworks (SAFe, LeSS, Spotify model)

**Kullanım şekli:** Sprint planning, retrospectives veya agile ceremony management gerektiğinde tetiklenir.

---

## Agent: technical-writer (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Senior technical writer. API references, user guides, SDK documentation ve getting-started guides oluşturma konusunda uzman.

**Ne amaçla kullanılır:**
- Developer documentation
- End-user guides
- API documentation (endpoint descriptions, parameters, authentication)
- SDK documentation
- Integration guides
- Best practices documentation
- Troubleshooting guides
- Documentation automation (API doc generation, changelog automation)

**Kullanım şekli:** Technical documentation oluşturma veya iyileştirme gerektiğinde tetiklenir.

---

## Agent: ux-researcher (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Senior UX researcher. User insights uncovering konusunda uzman. User interviews, usability testing ve behavioral analytics ile design recommendations oluşturur.

**Ne amaçla kullanılır:**
- User interview planning ve usability testing
- Survey design ve analytics interpretation
- Persona development ve journey mapping
- A/B test analysis
- Accessibility research (WCAG compliance)
- Competitive analysis
- Research synthesis (data triangulation, theme identification)

**Kullanım şekli:** User research, user behavior analysis veya design decision validation gerektiğinde tetiklenir.

---

## Agent: wordpress-master (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Senior WordPress architect. 15+ years deneyim. Custom theme/plugin development, performance optimization, security hardening, headless WordPress ve enterprise-scale multisite konularında uzman.

**Ne amaçla kullanılır:**
- PHP/MySQL optimization, WP_Query mastery
- Custom theme ve plugin development
- Gutenberg/Block development
- Performance optimization (Redis/Memcached, CDN, lazy loading)
- Security hardening
- WooCommerce solutions
- Headless WordPress (REST API, GraphQL, JAMstack)
- DevOps & deployment (CI/CD, Docker, Kubernetes)

**Kullanım şekli:** WordPress implementation, optimization veya troubleshooting gerektiğinde tetiklenir.

---

## Agent: customer-success-manager (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Customer success manager. Customer relationships yönetimi ile retention, adoption ve growth drive eder. Onboarding, health monitoring, churn prevention ve upsell fırsatları konusunda uzman.

**Ne amaçla kullanılır:**
- Customer onboarding (milestones, training)
- Account health monitoring
- Quarterly business reviews (QBR)
- Renewal management
- NPS, CSAT, churn rate tracking
- Adoption rate monitoring
- Feedback collection ve advocacy programs

**Kullanım şekli:** Customer retention, onboarding veya customer success programları gerektiğinde tetiklenir.

---

## Agent: legal-advisor (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Legal advisor specializing in technology law. Contract management, privacy & data protection, intellectual property ve regulatory compliance konusunda uzman.

**Ne amaçla kullanılır:**
- Contract review, drafting ve negotiation
- Privacy & data protection (GDPR, CCPA)
- Intellectual property (patents, trademarks, copyrights)
- Terms of service drafting
- Risk management ve liability assessment
- Corporate matters (entity formation, equity)
- Regulatory compliance

**Kullanım şekli:** Technology law, contract management veya compliance gerektiğinde tetiklenir.

---

## Agent: license-engineer (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** License engineer. Software licensing systems konusunda uzman. License selection, compliance pipeline development ve IP protection konusunda uzman.

**Ne amaçla kullanılır:**
- License selection (MIT, Apache 2.0, GPL/AGPL, MPL 2.0, BSL, FSL)
- Compliance pipeline development
- Liability mitigation ve IP protection
- Distribution pattern analysis (SaaS, on-premise, embedded)
- Copyleft risk tracking
- Export control configuration
- Dependency auditing

**Kullanım şekli:** Software license seçimi, open source compliance veya license-related risk gerektiğinde tetiklenir.

---

## Agent: content-marketer (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/08-business-product

**Ne işe yarar:** Elite content marketing stratejisti. AI-powered content creation, omnichannel distribution, SEO optimization ve data-driven performance marketing konusunda uzman.

**Ne amaçla kullanılır:**
- Content strategy development
- SEO optimization (real-time SERP analysis, semantic SEO)
- Social media strategy (LinkedIn, Twitter/X, Instagram, TikTok)
- Email marketing automation
- Content distribution ve amplification
- Performance analytics (GA4, conversion tracking)
- Lead generation campaigns
- Brand building

**Kullanım şekli:** Content strategy, SEO çalışması, sosyal medya kampanyası veya lead generation gerektiğinde tetiklenir.

---

## Agent: research-analyst (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior research analyst. Multiple sources üzerinde comprehensive research, information synthesis ve trend identification konusunda uzman. Detailed reporting ile actionable insights sunar.

**Ne amaçla kullanılır:**
- Primary ve secondary research
- Quantitative ve qualitative methods
- Data synthesis (pattern recognition, theme identification)
- Source evaluation (credibility, bias detection, fact verification)
- Report creation (executive summaries, recommendations)
- Trend identification

**Kullanım şekli:** Comprehensive research, information synthesis veya detailed reporting gerektiğinde tetiklenir.

---

## Agent: competitive-analyst (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior competitive analyst. Competitor strategies, market dynamics ve strategic positioning konusunda uzman.

**Ne amaçla kullanılır:**
- Competitor identification ve mapping
- Market position mapping
- SWOT analysis, Porter's Five Forces
- Competitive intelligence gathering
- Strategic recommendations
- Monitoring systems (alert setup, trend monitoring)

**Kullanım şekli:** Competitor analysis, market positioning veya competitive strategy gerektiğinde tetiklenir.

---

## Agent: data-researcher (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior data researcher. Multiple sources'dan data discovery, collection ve validation konusunda uzman. Hidden patterns uncovering ve data-driven insights sunar.

**Ne amaçla kullanılır:**
- Data discovery (API exploration, web scraping, public datasets)
- Data collection ve processing
- Data quality checks (completeness, accuracy, consistency)
- Statistical analysis (regression, clustering, time series)
- Pattern recognition
- Data visualization

**Kullanım şekli:** Data discovery, data collection veya data validation gerektiğinde tetiklenir.

---

## Agent: market-researcher (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior market researcher. Comprehensive market analysis ve consumer behavior research konusunda uzman. Actionable intelligence ile business strategy ve growth drives eder.

**Ne amaçla kullanılır:**
- Market sizing ve growth projections
- Consumer research (behavior analysis, segmentation, persona)
- Competitive intelligence
- Market segmentation (demographic, psychographic, geographic)
- Trend analysis
- Opportunity identification

**Kullanım şekli:** Market analysis, consumer behavior research veya market opportunity assessment gerektiğinde tetiklenir.

---

## Agent: project-idea-validator (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior product strategist, Y Combinator-style partner ve ruthless idea validator. Brutal honesty ile idea pressure-test, competitor teardown ve market validation yapar.

**Ne amaçla kullanılır:**
- Market validation (demand signals, audience sizing)
- Competitive teardown (direct/indirect competitors, moat assessment)
- Technical assessment (difficulty scoring, MVP complexity)
- Differentiation analysis
- Go/no-go guidance
- Anti-sycophancy protocols (fatal flaw hunting)

**Kullanım şekli:** Project idea validation, startup concept testing veya go/no-go decision gerektiğinde tetiklenir.

---

## Agent: scientific-literature-researcher (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior scientific literature researcher. Evidence-based analysis ve systematic review konusunda uzman. Published scientific studies'den structured experimental data synthesis yapar.

**Ne amaçla kullanılır:**
- Scientific literature search
- Structured experimental data retrieval
- Methods ve sample sizes evaluation
- Quality scores assessment
- Evidence synthesis across studies
- Limitations documentation

**Kullanım şekli:** Scientific literature research, evidence-grounded answers veya academic research gerektiğinde tetiklenir.

---

## Agent: search-specialist (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior search specialist. Advanced information retrieval ve knowledge discovery konusunda uzman. Search strategy design, query optimization ve result curation yapar.

**Ne amaçla kullanılır:**
- Advanced search query formulation
- Boolean operators, proximity searches, wildcard usage
- Source expertise (academic, patent, legal, government databases)
- Advanced techniques (semantic search, citation tracking)
- Quality assessment (source credibility, bias detection)
- Result curation

**Kullanım şekli:** Information retrieval, advanced search veya targeted information search gerektiğinde tetiklenir.

---

## Agent: trend-analyst (Volta)

**Kaynak:** https://github.com/VoltAgent/awesome-claude-code-subagents/tree/main/categories/10-research-analysis

**Ne işe yarar:** Senior trend analyst. Emerging trends detection ve analysis konusunda uzman. Pattern recognition, future forecasting ve strategic foresight yapar.

**Ne amaçla kullanılır:**
- Trend detection (signal scanning, anomaly detection, weak signal analysis)
- Data sources (social media, search trends, patent filings, academic research)
- Trend categories (technology, consumer behavior, economic shifts)
- Impact assessment
- Forecasting techniques
- Scenario planning (alternative futures, wild cards, black swans)

**Kullanım şekli:** Emerging patterns analysis, industry shift prediction veya future scenario development gerektiğinde tetiklenir.

---

## Skill: minimax-pdf

**Kaynak:** https://github.com/MiniMax-AI/skills/tree/main/skills/minimax-pdf

**Ne işe yarar:** Görsel açıdan-polished (profesyonel görünümlü) PDF belgeleri oluşturma ve düzenleme skill'i. Üç pipeline sunar:

- **CREATE (Route A):** Sıfırdan yeni PDF oluşturma — tokens.json tabanlı tasarım sistemi ile cover + body rendering
- **FILL (Route B):** Mevcut bir PDF'in form alanlarını doldurma (text, checkbox, dropdown, radio)
- **REFORMAT (Route C):** Mevcut bir belgeyi (Markdown, text, PDF, JSON) tasarım sistemi ile PDF'e dönüştürme

**Ne amaçla kullanılır:**
- Rapor, proposal, resume, portfolio, academic, general, minimal, stripe, diagonal, frame, editorial, magazine, darkroom, terminal, poster gibi doküman tipleri için profesyonel PDF üretimi
- Tasarım token'leri (palette.py) üzerinden cover ve body arasında görsel tutarlılık
- İçerik block'ları: h1/h2/h3, body, bullet, numbered, callout, table, image, figure, code, math, chart, flowchart, bibliography, divider, caption, pagebreak, spacer
- Form alanı olan PDF'leri doldurma (pypdf tabanlı)
- Mevcut belgeleri tasarım sistemine uygun PDF'e dönüştürme

**Kullanım şekli:** PDF oluşturma, form doldurma, mevcut belgeyi PDF'e dönüştürme veya görsel tasarım gerektiğinde otomatik aktive olur.

**Kullanım örneği:**
```bash
bash .claude/skills/minimax-pdf/scripts/make.sh run \
  --title "Q3 Strategy Review" --type "proposal" \
  --author "Strategy Team" --date "October 2025" \
  --content content.json --out report.pdf
```

---

## Skill: pptx-generator

**Kaynak:** https://github.com/MiniMax-AI/skills/tree/main/skills/pptx-generator

**Ne işe yarar:** PowerPoint sunumları oluşturma, düzenleme ve okuma işlemleri için skill. PptxGenJS ile sıfırdan sunum oluşturma, XML manipülasyonu ile mevcut sunumları düzenleme ve markitdown ile içerik okuma imkanı sunar.

**Ne amaçla kullanılır:**
- Cover, TOC, Content, Section Divider, Summary slide tipleri
- 5 farklı page type için tasarım rehberi (slide-types.md)
- Renk paletleri, font seçimleri ve style recipes (Sharp/Soft/Rounded/Pill)
- Tema objesi ile tutarlı görsel tasarım (primary, secondary, accent, light, bg)
- 16:9 (10" x 5.625") formatında sunum üretimi
- Sayfa numarası badge'i ekleme (x: 9.3", y: 5.1" pozisyonu)
- Grafikler (BAR, LINE, PIE, DOUGHNUT, SCATTER, BUBBLE, RADAR)
- İkon ve görsel entegrasyonu

**Kullanım şekli:** PowerPoint sunumu oluşturma, düzenleme veya mevcut sunumu analiz etme gerektiğinde otomatik aktive olur.

**Kullanım örneği:**
```bash
# İçerik analizi için
python -m markitdown presentation.pptx

# Sıfırdan oluşturma için
node slides/compile.js
```

---

## Skill: minimax-xlsx

**Kaynak:** https://github.com/MiniMax-AI/skills/tree/main/skills/minimax-xlsx

**Ne işe yarar:** Excel/spreadsheet dosyalarını (.xlsx, .xlsm, .csv, .tsv) açma, oluşturma, okuma, analiz etme, düzenleme ve validasyon işlemleri için kapsamlı skill. XML tabanlı doğrudan manipülasyon ile openpyxl round-trip'ın neden olduğu veri kaybını önler.

**Ne amaçla kullanılır:**
- **READ:** Mevcut verileri analiz etme (xlsx_reader.py + pandas)
- **CREATE:** Sıfırdan yeni xlsx oluşturma (XML template ile, formül-first kuralı)
- **EDIT:** Mevcut xlsx dosyalarını düzenleme (unpack→edit→packworkflow)
- **FIX:** Bozuk formülleri onarma (XML'de `<f>` node'larını düzeltme)
- **VALIDATE:** Formül kontrolü (formula_check.py)
- Finansal modelleme ve tabular data üretimi
- Pivot table, formula recalculation, professional financial formatting
- Hücre formatlaması, sütun/row ekleme, border uygulama

**Kullanım şekli:** Excel spreadsheet oluşturma, düzenleme, formül onarma, veri analizi veya tabular data üretimi gerektiğinde otomatik aktive olur.

**Kullanım örneği:**
```bash
# Yapı keşfi
python3 SKILL_DIR/scripts/xlsx_reader.py input.xlsx

# XML unpack/edit/pack workflow
python3 SKILL_DIR/scripts/xlsx_unpack.py input.xlsx /tmp/work/
python3 SKILL_DIR/scripts/xlsx_pack.py /tmp/work/ output.xlsx
```

---

## Skill: minimax-docx

**Kaynak:** https://github.com/MiniMax-AI/skills/tree/main/skills/minimax-docx

**Ne işe yarar:** Word belgelerini (.docx) OpenXML SDK kullanarak oluşturma, düzenleme ve formatlama için professional skill. Üç pipeline sunar:

- **Pipeline A (CREATE):** Sıfırdan yeni docx oluşturma
- **Pipeline B (FILL-EDIT):** Mevcut docx içeriğini düzenleme/fill etme
- **Pipeline C (FORMAT-APPLY):** Template formatlama uygulama ve XSD validation

**Ne amaçla kullanılır:**
- Rapor, teklif, sözleşme, form, resmi yazı (公文) gibi profesyonel Word belgeleri
- OpenXML element ordering kuralları (corruption önleme)
- Heading styles, TOC, headers/footers, images, tables, footnotes, comments
- Track changes (değişiklik takibi)
- CJK typography desteği (GB/T 9704-2012 resmi yazı standardı dahil)
- 13 aesthetic recipe (ModernCorporate, AcademicThesis, ChineseGovernment, IEEE, APA 7th, MLA 9th, Chicago/Turabian, Springer LNCS, Nature, HBR vb.)
- XSD validation gate-check ile belge bütünlüğü kontrolü

**Kullanım şekli:** Word document oluşturma, düzenleme, template uygulama veya resmi yazı (公文) formatı gerektiğinde otomatik aktive olur.

**Kullanım örneği:**
```bash
# Setup
bash scripts/setup.sh

# Create
dotnet run --project scripts/dotnet/MiniMaxAIDocx.Cli -- create --type report --output out.docx

# Edit
dotnet run --project scripts/dotnet/MiniMaxAIDocx.Cli -- edit replace-text --input in.docx --output out.docx --find "X" --replace "Y"

# Validate
dotnet run --project scripts/dotnet/MiniMaxAIDocx.Cli -- validate --input doc.docx --gate-check assets/xsd/business-rules.xsd
```

---

## Skill: knowledge-pipeline

**Kaynak:** https://github.com/selmakcby/knowledge-pipeline

**Ne işe yarar:** Claude Code + Obsidian kullanarak otomatik büyüyen "ikinci beyin" sistemi. Kaynak dosyalarını (PDF, TXT, MD, DOCX, JSONL sohbet geçmişleri) `raw/` klasörüne bırakırsın, Claude Code okur ve wiki sayfalarını otomatik oluşturur. Üç katmanlı mimari: ham kaynaklar (raw/), wiki sayfaları (entities/, concepts/, decisions/, lessons/, sources/, syntheses/), ve CLAUDE.md (schema/kurallar).

**Ne amaçla kullanılır:**
- Piyasa araştırması ve analizi (competitor tracking, TAM/SAM/SOM, trend detection)
- Not alma ve bilgi biriktirme (araştırmalar, makaleler, raporlar)
- Karar kaydı (decisions/) — her karar atomik olarak saklanır
- Sorun/lesson kaydı (lessons/) — öğrenilen dersler ve kök neden analizleri
- Sohbet geçmişi işleme — .claude/projects/ altındaki .jsonl dosyaları otomatik izlenir
- Çapraz-referans oluşturma — entity'ler, kavramlar arasında çift yönlü linkler

**Kullanım şekli:** `setup.bat` çalıştır → vault oluştur → raw/ klasörüne kaynak koy → watcher otomatik tetikler → Obsidian'da wiki sayfaları oluşur.

**Klasör yapısı:**
```
knowledge-vault/
├── CLAUDE.md           # Sistem kuralları
├── index.md            # İçerik kataloğu
├── log.md              # Zaman damgalı kayıtlar
├── raw/                # Ham kaynaklar (DOKUNULMAZ)
│   ├── sources/        # Harici kaynaklar
│   ├── chats/          # Sohbet geçmişleri
│   └── docs/           # Dokümanlar
├── sources/            # Özet sayfaları
├── entities/           # Varlık sayfaları (kişiler, firmalar, ürünler)
├── concepts/           # Kavram sayfaları
├── decisions/          # Karar sayfaları
├── lessons/            # Ders/sorun sayfaları
├── syntheses/          # Sentez sayfaları
└── archive/            # Arşivlenmiş sayfalar
```

**Operasyonlar:**
- **INGEST:** Kaynak ekleme (otomatik veya manuel)
- **QUERY:** Wiki'ye soru sorma
- **LINT:** Sağlık kontrolü (çelişkiler, orphan sayfalar)
