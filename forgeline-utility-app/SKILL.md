---
name: forgeline-utility-app
description: >-
  Template para criar novo app Flutter da linha Forgeline (utilitários offline-first, Tier 1/2).
  Dado: nome, slug, accent color e features — guia copiar lib/core/* do ScanForge, trocar identidade
  (package/cor/nome/ícone/ProductIds), definir free vs Pro, gerar ASO/paywall/onboarding no padrão
  da linha e entregar o pacote completo na Área de Trabalho (AAB + screenshots + ASO + legal).
  Invocar quando: "PDFForge", "FileForge", "SignForge", "ReceiptForge", "novo app Forgeline" ou
  qualquer utilitário da linha. NÃO usar para apps de frases/mensagens em PT-BR (ver design-premium-frases).
---

# Forgeline — Skill: Novo App Utilitário (Flutter)

**Fonte canônica:** `C:\Users\Particular\Desktop\forgeline-scanforge` (ScanForge v1 — Flutter).
Quando um detalhe técnico estiver ambíguo, abrir o arquivo correspondente no ScanForge e copiar.
Trabalhe **em fases com commit por fase**. Builds e git SEMPRE via **PowerShell** (nunca Bash).
NUNCA hardcode preços, moedas ou strings dentro do código Dart.

---

## A. Entrada esperada (coletar antes de iniciar)

Pedir ao usuário se não fornecido:
- **Nome do app** (ex.: `PDFForge`)
- **Slug** (ex.: `pdfforge`) — usado no package ID e product IDs
- **Accent color** (ex.: `#DC2626`) — único token que muda por app no design system
- **Core feature** (ex.: "PDF reader, editor, annotations, form filler")
- **Free tier**: o que é grátis e qual é o limite (ex.: "open/view: unlimited; edit: 3/day")
- **Pro benefits**: 4–6 benefícios do paywall
- **Onboarding 3 telas**: ícone + título + subtítulo de cada

---

## B. Stack da linha Forgeline (Flutter)

```yaml
# pubspec.yaml — dependências base da linha (versões verificadas no ScanForge)
dependencies:
  flutter:
    sdk: flutter
  google_fonts: ^6.3.0        # Inter (sem bundle manual de TTF)
  lucide_icons_flutter: ^4.0.3
  provider: ^6.1.2
  go_router: ^14.6.3
  sqflite: ^2.4.0
  path_provider: ^2.1.0
  shared_preferences: ^2.3.2
  path: ^1.9.0
  in_app_purchase: ^3.2.0
  permission_handler: ^11.3.1
  share_plus: ^10.1.4
  uuid: ^4.5.1
  intl: ^0.19.0
  flutter_local_notifications: ^18.0.0
```

Adicionar por app conforme necessidade:
- `camera: ^0.11.0` — apps de scanner/câmera
- `image: ^4.3.0` — processamento de imagem
- `pdf: ^3.11.0` ou `printing: ^5.13.0` — geração de PDF
- `google_mlkit_text_recognition: ^0.13.0` — OCR
- `local_auth: ^2.3.0` — App Lock biométrico

---

## C. O que NUNCA muda (copiar diretamente do ScanForge)

```
lib/core/theme/app_colors.dart   # AppColors com accent placeholder, tokens Forgeline
lib/core/theme/app_theme.dart    # AppTheme.light() / dark() — Material 3, Inter
lib/core/billing/entitlement.dart        # Entitlement sealed, offline cache 7 dias
lib/core/billing/purchase_service.dart  # PurchaseService (in_app_purchase)
lib/core/common/app_state.dart   # ThemeMode, onboardingDone, shared_preferences
lib/screens/onboarding/          # OnboardingScreen 3 páginas parametrizável
lib/screens/settings/            # SettingsScreen base (tema, Pro, restaurar)
lib/shared/main_shell.dart       # NavigationBar + FAB Scan
lib/navigation/app_router.dart   # GoRouter com redirect onboarding
```

**Princípios que NUNCA mudam:**
- Offline-first absoluto: nenhuma função principal precisa de internet
- Nenhum SDK de analytics, ads ou tracking — AnalyticsTracker é sempre NoOp
- Sem hardcode de preços: sempre `ProductDetails.localizedPrice`
- Fontes via `google_fonts` (Inter) — sem bundle manual de TTF
- Compatible com TODAS as arquiteturas — Flutter gera automático
- Sem Brasil no lançamento: Tier 1 (EUA, UK, AU, CA) + Tier 2 (EU, ES, MX)
- Tema claro e escuro; Dynamic Color desligado (preservar marca ForgeBlue)
- targetSdk 36, minSdk 26

---

## D. O que MUDA por app (checklist completo)

```
[ ] Package: com.forgelinelabs.{slug}
[ ] pubspec.yaml: name, description, version 1.0.0+1
[ ] android/app/build.gradle.kts: applicationId
[ ] android/app/src/main/AndroidManifest.xml: label
[ ] ios/Runner/Info.plist: CFBundleName
[ ] lib/core/theme/app_colors.dart: accent color ({slug}Blue = Color(0xFF______))
[ ] lib/core/theme/app_theme.dart: referência à nova cor accent
[ ] lib/core/billing/purchase_service.dart: productPro = '{slug}_pro', productLifetime = '{slug}_pro_lifetime'
[ ] lib/screens/onboarding/: 3 páginas (ícone + título + subtítulo do domínio)
[ ] lib/screens/home/: tela principal do domínio (library de documentos/arquivos/etc)
[ ] lib/data/: modelo de dados principal + sqflite schema
[ ] lib/screens/settings/: seção "More from Forgeline" com os outros apps
[ ] assets/images/: imagens do onboarding (placeholder ou Lottie)
[ ] CLAUDE.md: nome, accent, free tier, fases
[ ] docs/PRIVACY_POLICY.md, docs/TERMS.md, docs/DATA_SAFETY.md
```

---

## E. Produtos de assinatura (padrão da linha)

| Tipo | Product ID | Base plan | Oferta |
|------|-----------|-----------|--------|
| Subscription | `{slug}_pro` | `weekly` (P1W) | — |
| | | `monthly` (P1M) | — |
| | | `annual` (P1Y) | `annual-trial-7d` (7 dias free, só novos assinantes) |
| In-app (non-consumable) | `{slug}_pro_lifetime` | — | `lifetimeEnabled = false` até testes |

**Regras de preço (configurar no Console, NUNCA no código):**

| Mercado | Weekly | Monthly | Annual (trial) | Lifetime |
|---------|--------|---------|----------------|---------|
| EUA/CA/AU/NZ/IE | $4.99 | $7.99 | $29.99 | $59.99 |
| Reino Unido | £4.49 | £6.99 | £27.99 | £54.99 |
| Zona do euro | €4.99 | €7.99 | €29.99 | €59.99 |
| PL/CZ/HU/RO | ~$2.49 eq. | ~$3.99 eq. | ~$17.99 eq. | ~$34.99 eq. |
| MX/CL/CO | ~$2.49 eq. | ~$3.99 eq. | ~$14.99 eq. | ~$29.99 eq. |

---

## F. Paywall (sem dark patterns — regras invioláveis)

- **X visível desde o início** — sem delay, sem esconder atrás de outros elementos
- Preços 100% via `ProductDetails.localizedPrice` — NUNCA chumbar valor ou moeda
- Annual pré-selecionado; Weekly como alternativa
- Badge "BEST VALUE · Save X%" — calcular: `((weeklyAnual - annual) / weeklyAnual * 100).toInt()`
- Offline → "Connect to internet to start trial — all free features work offline"
- Disclosure: preço exato, período, renovação automática, "Cancel anytime in Google Play"
- Restore purchases visível (link no rodapé)

```dart
// lib/screens/paywall/paywall_screen.dart — padrão
// Gatilhos: onboarding final, feature_tapped, limit_reached, settings_upgrade
```

---

## G. Entitlement offline-first

```dart
// Copiar lib/core/billing/entitlement.dart do ScanForge sem modificação.
// Cache no SharedPreferences: isPro + source + lastVerifiedAt.
// Se Play indisponível → usar cache por até 7 dias.
// Expor via PurchaseService (ChangeNotifier) consumido por Provider.
```

---

## H. Build / Android

```
// android/app/build.gradle.kts (Flutter gera automático — não mudar estrutura)
// Verificar que targetSdk = 36, minSdk = 26 no flutter_project
// 16KB page size: flutter build appbundle já garante automaticamente
// Kotlin: usar versão do Flutter (não fixar manualmente)
```

```powershell
flutter build appbundle --release   # AAB para Play Console
flutter build apk --release         # APK universal (testar no device)
flutter analyze && flutter test     # antes de qualquer entrega
```

---

## I. Seção "More from Forgeline" (Settings)

```dart
// lib/screens/settings/more_apps_section.dart
class ForgelineApp {
  final String name, packageName, shortDescription;
  final IconData icon;
  const ForgelineApp({required this.name, required this.packageName,
    required this.shortDescription, required this.icon});
  String get playStoreUrl => 'https://play.google.com/store/apps/details?id=$packageName';
}

// Adicionar ao settings de TODOS os apps ao lançar novo app
const forgelineApps = [
  ForgelineApp(name: 'ScanForge', packageName: 'com.forgelinelabs.scanforge',
    shortDescription: 'PDF Scanner & OCR', icon: LucideIcons.scanLine),
];
```

---

## J. Privacy checklist (inegociável)

```
[ ] Nenhuma chamada HTTP no app (usar flutter_network_profiler para verificar)
[ ] Nenhum SDK de analytics/ads — zero trackers no pubspec.yaml
[ ] Verificar permissões do merged manifest final (AndroidManifest gerado pelo pub)
[ ] Arquivos do usuário em getApplicationDocumentsDirectory() (não external público)
[ ] Nenhum dado de usuário nos logs de release (kDebugMode antes de print)
[ ] Gerar docs/PRIVACY_POLICY.md e docs/TERMS.md para hospedar (GitHub Pages)
[ ] Preencher docs/DATA_SAFETY.md honestamente (in_app_purchase = dados de pagamento Play)
```

---

## K. Delivery package (Desktop — só terminou quando isso existir)

```
{AppName}-Release-v1.0.0/
├── 01-builds/
│   ├── {App}-v1.0.0-release.aab      (AAB assinado para Play Console)
│   ├── {App}-v1.0.0-release.apk      (APK universal, testar no device)
│   └── BUILD_INFO.md                 (versionCode, targetSdk, permissões)
├── 02-signing/
│   ├── upload-keystore.jks
│   └── IMPORTANT-BACKUP-THIS.md
├── 03-store-listing/
│   └── {locale}/title.txt + short.txt + full.txt + release_notes.txt
├── 05-screenshots/
│   └── {locale}/phone/01.png...08.png (1080×1920)
├── 06-graphics/
│   ├── icon-512.png
│   └── feature-graphic-1024x500.png
├── 07-legal/
│   ├── privacy-policy.md
│   └── terms.md
└── 08-play-console/
    ├── data-safety.md
    ├── subscriptions-setup.md
    └── launch-checklist.md
```

---

## L. Fases de execução (commit ao final de cada)

1. **Fundação** — `flutter create`, pubspec, tema accent, go_router, onboarding 3 telas, billing stub, AppState, CI
2. **Armazenamento** — modelo de dados principal, sqflite schema, home library com CRUD, busca
3. **Core feature** — a função principal do app (scanner, PDF reader, etc.)
4. **Exportação** — share_plus, MediaStore, SAF, PDF/formatos de saída
5. **Billing** — PurchaseService completo, paywall, trial 7d, lembrete notificação, restaurar
6. **Features Pro** — tudo que fica atrás do paywall
7. **Polimento** — acessibilidade (semantics, contraste AA, 48dp targets), dark mode, R8
8. **Release** — AAB assinado, delivery package, flutter analyze limpo
9. **Template** — atualizar skill + moreApps nos outros apps da linha

---

## M. Backlog da linha Forgeline

| App | Slug | Accent | Core feature |
|-----|------|--------|-------------|
| **ScanForge** | scanforge | #2563EB (blue) | APP 1 ATIVO — PDF scanner + OCR (Flutter) |
| PDFForge | pdfforge | #DC2626 (red) | PDF reader, editor, anotações |
| FileForge | fileforge | #0D9488 (teal) | gerenciador de arquivos |
| SignForge | signforge | #7C3AED (purple) | assinatura de documentos |
| ReceiptForge | receiptforge | #D97706 (amber) | recibos e controle de despesas |
| IDForge | idforge | #0F766E (green) | cofre de documentos de identidade |
