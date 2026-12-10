# WeatherFeed 🌤️

Aplicativo Android de previsão do tempo com clima atual, previsão de 5 dias, busca de cidades e escolha da unidade de temperatura (°C / °F).

![Android](https://img.shields.io/badge/Android-API%2026%2B-3DDC84?logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-8.13-02303A?logo=gradle&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/API-OpenWeatherMap-EB6E4B)

---

## Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Funcionalidades](#funcionalidades)
- [Screenshots](#screenshots)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Fluxo de dados](#fluxo-de-dados)
- [API utilizada](#api-utilizada)
- [Pré-requisitos](#pré-requisitos)
- [Como executar](#como-executar)
- [Comandos úteis](#comandos-úteis)
- [Permissões](#permissões)
- [Design System](#design-system)
- [Detalhes de implementação](#detalhes-de-implementação)
- [Integração contínua (CI)](#integração-contínua-ci)
- [Solução de problemas](#solução-de-problemas)
- [Como contribuir](#como-contribuir)
- [Licença](#licença)

---

## Sobre o projeto

O **WeatherFeed** é um app de clima nativo para Android construído com **Kotlin**, **XML Views**, **Fragments** e **Navigation Component**, seguindo o padrão **MVVM** com `ViewModel` + `StateFlow`.

O app consome a API pública do **OpenWeatherMap** para obter:

- Clima atual da localização do usuário (ou da cidade escolhida);
- Previsão de 5 dias em intervalos de 3 horas;
- Busca de cidades por nome (geocoding).

Toda a interface é construída com os componentes do **[WeatherFeed Design System](https://github.com/veronezzi/weatherfeed-design-system)** (implementação XML/View), distribuído via JitPack.

- **Nome do app:** WeatherFeed
- **Package / Application ID:** `com.weatherfeed.app`
- **Versão:** 1.0.0 (`versionCode 1`)
- **Repositório:** <https://github.com/PedroAmaralMartins/WeatherFeed>

---

## Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| 🌡️ **Clima atual** | Temperatura, condição, sensação térmica, umidade e velocidade do vento |
| 📅 **Previsão de 5 dias** | Máxima e mínima por dia, condição e ícone representativo |
| 🔍 **Busca de cidades** | Pesquisa por nome via geocoding, com *debounce* de 500 ms e até 10 resultados |
| 📍 **Localização** | Detecta a localização do usuário com `FusedLocationProviderClient` e cacheia as coordenadas |
| 🌎 **Seleção de cidade** | Ao tocar em um resultado, as coordenadas são salvas e o app volta para a tela inicial |
| 🌡️ **Unidade de temperatura** | Alternância entre Celsius e Fahrenheit, persistida em `SharedPreferences` |
| 🚀 **Splash Screen** | Splash nativa usando a `androidx.core:core-splashscreen` |
| 🖥️ **Edge-to-edge** | Layout moderno com tratamento de *insets* (barras do sistema e *cutout*) |
| ⚠️ **Estados de erro** | Telas de carregamento, erro e botão "Tentar novamente" |
| 🇧🇷 **Português** | Textos localizados e respostas da API em `pt_br` |

---

## Screenshots

> Adicione as capturas de tela em `docs/screenshots/` e referencie aqui. Sugestão de arquivos:
> `home.png`, `forecast.png`, `search.png`, `settings.png`.

| Clima | Previsão 5 dias | Buscar | Configurações |
|---|---|---|---|
| Tela inicial | Próximos dias | Busca de cidades | Unidade de temperatura |

---

## Tecnologias

| Camada | Tecnologia / Versão |
|---|---|
| **Linguagem** | Kotlin `2.2.10` |
| **UI** | XML Views + Material 3 (`com.google.android.material:material 1.14.0`) |
| **Design System** | [`weatherfeed-design-system 1.3.0`](https://github.com/veronezzi/weatherfeed-design-system) (JitPack) |
| **Arquitetura** | MVVM + Repository |
| **Navegação** | Navigation Component `2.7.6` (Fragments + NavGraph) |
| **Estado** | `ViewModel` + `StateFlow` + `sealed class/interface` |
| **Rede** | Retrofit `2.9.0` + OkHttp + Gson |
| **Async** | Kotlin Coroutines `1.7.3` + Flow |
| **Localização** | Google Play Services Location `21.1.0` |
| **Preferências** | `SharedPreferences` |
| **Splash Screen** | `androidx.core:core-splashscreen 1.0.1` |
| **Build** | Android Gradle Plugin `8.13.2` + Gradle `8.13` |
| **SDKs** | `minSdk 26` · `targetSdk 34` · `compileSdk 36` |
| **Java/JVM** | Java `11` (source/target e `jvmTarget`) |
| **API de clima** | [OpenWeatherMap](https://openweathermap.org/api) |

As versões ficam centralizadas em [`gradle/libs.versions.toml`](gradle/libs.versions.toml) (Version Catalog).

---

## Arquitetura

O projeto segue uma organização em camadas, com separação entre dados, apresentação e utilitários:

```
┌───────────────────────────────────────────────┐
│                   UI (Fragments)              │
│  HomeFragment · ForecastFragment ·            │
│  SearchFragment · SettingsFragment            │
└──────────────────────┬────────────────────────┘
                       │ observa StateFlow
┌──────────────────────▼────────────────────────┐
│              ViewModels (MVVM)                │
│  HomeViewModel · ForecastViewModel ·          │
│  SearchViewModel                              │
└──────────────────────┬────────────────────────┘
                       │ chama suspend functions
┌──────────────────────▼────────────────────────┐
│                 Repository                    │
│  WeatherRepository (Result<T>)                │
└──────────────────────┬────────────────────────┘
                       │
┌──────────────────────▼────────────────────────┐
│             Remote (Retrofit)                 │
│  WeatherApiService · RetrofitClient           │
└──────────────────────┬────────────────────────┘
                       │ HTTPS
                 OpenWeatherMap API
```

**Características da arquitetura:**

- **MVVM:** cada tela possui seu `Fragment` + `ViewModel` + `UiState`.
- **Injeção de dependência manual:** `AppContainer` cria o `WeatherRepository` de forma *lazy*; cada ViewModel expõe uma `Factory` (`viewModelFactory`) usada pelo Fragment via `by viewModels`.
- **Tratamento de erro:** o `Repository` encapsula chamadas em `Result<T>` e repassa exceções (preservando `CancellationException`).
- **Estado imutável:** as telas reagem a `StateFlow` com `repeatOnLifecycle(STARTED)`.
- **Separação de responsabilidades:** conversão de unidades em `TemperatureUtils`, agrupamento da previsão em `ForecastUtils`.

---

## Estrutura do projeto

```
WeatherFeed/
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       └── build.yml              # CI: build de debug em Pull Requests
├── app/
│   ├── build.gradle.kts           # Configuração do módulo + leitura da API key
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/weatherfeed/app/
│       │   │   ├── MainActivity.kt
│       │   │   ├── data/
│       │   │   │   ├── model/
│       │   │   │   │   ├── WeatherResponse.kt
│       │   │   │   │   ├── ForecastResponse.kt
│       │   │   │   │   └── GeocodingResponse.kt
│       │   │   │   ├── remote/
│       │   │   │   │   ├── RetrofitClient.kt
│       │   │   │   │   └── WeatherApiService.kt
│       │   │   │   └── repository/
│       │   │   │       └── WeatherRepository.kt
│       │   │   ├── navigation/
│       │   │   │   └── BottomTabNavigator.kt
│       │   │   ├── ui/
│       │   │   │   ├── home/
│       │   │   │   │   ├── HomeFragment.kt
│       │   │   │   │   ├── HomeViewModel.kt
│       │   │   │   │   └── WeatherUiState.kt
│       │   │   │   ├── forecast/
│       │   │   │   │   ├── ForecastFragment.kt
│       │   │   │   │   ├── ForecastViewModel.kt
│       │   │   │   │   ├── ForecastUiState.kt
│       │   │   │   │   └── ForecastAdapter.kt
│       │   │   │   ├── search/
│       │   │   │   │   ├── SearchFragment.kt
│       │   │   │   │   ├── SearchViewModel.kt
│       │   │   │   │   ├── SearchUiState.kt
│       │   │   │   │   └── SearchAdapter.kt
│       │   │   │   └── settings/
│       │   │   │       └── SettingsFragment.kt
│       │   │   └── utils/
│       │   │       ├── AppContainer.kt
│       │   │       ├── DailyForecast.kt
│       │   │       ├── PrefsManager.kt
│       │   │       └── TemperatureUtils.kt
│       │   └── res/
│       │       ├── layout/            # activity_main, fragment_*, item_*
│       │       ├── navigation/
│       │       │   └── nav_graph.xml
│       │       ├── values/            # strings, colors, themes, dimens
│       │       ├── values-night/
│       │       ├── drawable/
│       │       └── mipmap-*/          # ícones do app
│       ├── test/                      # testes unitários (template)
│       └── androidTest/               # testes instrumentados (template)
├── gradle/
│   ├── libs.versions.toml             # Version Catalog
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts                # Repositórios (Google, Maven Central, JitPack)
├── gradle.properties
├── gradlew / gradlew.bat
└── README.md
```

### Telas e navegação

O app tem 4 abas, controladas por `WeatherBottomNavView` + `NavHostFragment`:

| Aba | Fragment | Rota no NavGraph |
|---|---|---|
| Clima | `HomeFragment` | `homeFragment` (start destination) |
| Previsão | `ForecastFragment` | `forecastFragment` |
| Buscar | `SearchFragment` | `searchFragment` |
| Configurações | `SettingsFragment` | `settingsFragment` |

A troca de abas usa `popUpTo(startDestination)` com `saveState`/`restoreState`, preservando o estado de cada aba. A tela de busca também navega para a Home ao selecionar uma cidade.

---

## Fluxo de dados

1. **Localização:** a Home verifica se há coordenadas salvas em `PrefsManager`. Se não houver, solicita permissão e usa `FusedLocationProviderClient` (`lastLocation` com timeout de 5 s; se necessário, uma atualização de alta precisão). As coordenadas são persistidas.
2. **Clima atual:** `HomeViewModel.loadWeather(lat, lon)` → `WeatherRepository.getCurrentWeather()` → Retrofit → `WeatherUiState`.
3. **Previsão:** `ForecastViewModel.loadForecast()` → API de forecast → `ForecastUtils.groupByDay()` converte os blocos de 3 h em até 5 dias.
4. **Busca:** cada digitação atualiza um `StateFlow`; o ViewModel aplica `debounce(500 ms)` + `distinctUntilChanged()` e consulta o geocoding.
5. **Seleção de cidade:** o adapter salva `lat`/`lon` no `PrefsManager` e navega para a Home, que recarrega ao voltar ao estado `RESUMED`.
6. **Unidade:** `SettingsFragment` grava `C` ou `F`; Home e Previsão formatam os valores com `TemperatureUtils` (a API é sempre consultada em métrico).

---

## API utilizada

Base URL: `https://api.openweathermap.org/`

| Endpoint | Uso | Parâmetros principais |
|---|---|---|
| `GET /data/2.5/weather` | Clima atual | `lat`, `lon`, `units=metric`, `lang=pt_br` |
| `GET /data/2.5/forecast` | Previsão (5 dias / 3 h) | `lat`, `lon`, `units=metric`, `cnt=40`, `lang=pt_br` |
| `GET /geo/1.0/direct` | Busca de cidades | `q`, `limit=10` |

A **API key** é injetada automaticamente como query parameter `appid` por um interceptor do OkHttp em `RetrofitClient`, e chega ao código via `BuildConfig.WEATHER_API_KEY`.

> 🔐 A chave é lida do `local.properties` em tempo de build e **não** é versionada.

---

## Pré-requisitos

Antes de rodar o projeto, você precisa de:

- **Android Studio** recente (compatível com AGP 8.13.2);
- **JDK 17** ou superior (recomendado para o Gradle/AGP);
- **Android SDK 36** instalado (o build usa `compileSdk = 36`);
- Um **emulador** ou dispositivo físico com **Android 8.0 (API 26)** ou superior;
- Conexão com a internet;
- Uma **API key gratuita do OpenWeatherMap**.

---

## Como executar

### 1. Clone o repositório

```bash
git clone https://github.com/PedroAmaralMartins/WeatherFeed.git
cd WeatherFeed
```

### 2. Obtenha uma API key do OpenWeatherMap

1. Acesse <https://openweathermap.org/api> e crie uma conta gratuita.
2. Copie sua chave em **API keys** no painel da conta.
3. Novas chaves podem levar alguns minutos para serem ativadas.

### 3. Configure o `local.properties`

Na **raiz do projeto**, crie (ou edite) o arquivo `local.properties` e adicione a chave:

```properties
sdk.dir=C\:\\Users\\seu_usuario\\AppData\\Local\\Android\\Sdk
WEATHER_API_KEY=sua_chave_aqui
```

> ⚠️ O `local.properties` está no `.gitignore`. **Nunca** commite sua chave.
> O build falha com a mensagem `WEATHER_API_KEY não encontrada no local.properties` caso a chave não esteja definida.

### 4. Sincronize e execute

- Abra o projeto no Android Studio e aguarde o **Gradle Sync**; ou
- Compile pela linha de comando:

```bash
# Windows
.\gradlew.bat assembleDebug

# macOS / Linux
./gradlew assembleDebug
```

O APK de debug será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

Para instalar em um dispositivo/emulador conectado:

```bash
# Windows
.\gradlew.bat installDebug

# macOS / Linux
./gradlew installDebug
```

### 5. Permita a localização

Na primeira abertura, conceda a permissão de localização para ver o clima da sua região. Se preferir, negue a permissão e use a aba **Buscar** para escolher uma cidade manualmente.

---

## Comandos úteis

| Comando | Descrição |
|---|---|
| `./gradlew assembleDebug` | Gera o APK de debug |
| `./gradlew installDebug` | Instala o debug no dispositivo/emulador |
| `./gradlew assembleRelease` | Gera o APK de release (sem assinatura configurada) |
| `./gradlew test` | Executa os testes unitários |
| `./gradlew connectedAndroidTest` | Executa os testes instrumentados (precisa de dispositivo) |
| `./gradlew lint` | Executa o Android Lint |
| `./gradlew clean` | Limpa os artefatos de build |

> No Windows, use `.\gradlew.bat` no lugar de `./gradlew`.

---

## Permissões

Declaradas em `app/src/main/AndroidManifest.xml`:

| Permissão | Motivo |
|---|---|
| `INTERNET` | Consumo da API do OpenWeatherMap |
| `ACCESS_COARSE_LOCATION` | Localização aproximada para o clima |
| `ACCESS_FINE_LOCATION` | Localização precisa para o clima |

As permissões de localização são solicitadas em tempo de execução (`RequestMultiplePermissions`), com fallback para a busca manual de cidade caso sejam negadas.

---

## Design System

A interface usa exclusivamente o **[WeatherFeed Design System](https://github.com/veronezzi/weatherfeed-design-system)** na versão XML/View:

```kotlin
// app/build.gradle.kts
implementation("com.github.veronezzi:weatherfeed-design-system:1.3.0")
```

Distribuído via **JitPack** (já configurado em `settings.gradle.kts`).

### Componentes utilizados

| Componente | Onde é usado |
|---|---|
| `WeatherTopBarView` | Barra superior da Home (localização + botão de busca) |
| `WeatherBottomNavView` | Navegação inferior com as 4 abas |
| `WeatherStatCardView` | Cards de sensação, umidade e vento |
| `WeatherForecastRowView` | Linha de cada dia na previsão |
| `WeatherSearchBarView` | Campo de busca de cidades |
| `WeatherCityRowView` | Item de resultado da busca |
| `WeatherSettingsRowView` | Linha de configuração |
| `WeatherTemperatureToggleView` | Toggle °C / °F |
| `WeatherConditionIcons` | Mapeia o código de ícone do OpenWeather para o drawable correspondente |

Também são usados estilos e tokens do design system, como `@style/WeatherText.*` e recursos `@color/weather_*`, `@dimen/weather_spacing_*`.

---

## Detalhes de implementação

- **Cache de previsão:** `ForecastViewModel` evita novas requisições por **15 minutos** (`CACHE_DURATION_MS`), a menos que o usuário force a atualização pelo botão de retry.
- **Seleção do ícone diário:** ao agrupar por dia, o app escolhe a entrada mais próxima do **meio-dia** para representar condição e ícone do dia.
- **Formatação de datas:** nomes de dias e meses em português (`pt-BR`), com o dia atual rotulado como **"Hoje"**.
- **Conversão de unidades:** a API responde em Celsius; a conversão para Fahrenheit é feita localmente em `TemperatureUtils`.
- **Vento:** a velocidade (m/s) é convertida para **km/h** na tela inicial.
- **Persistência:** `PrefsManager` usa `SharedPreferences` (`weather_prefs`) para guardar as últimas coordenadas e a unidade de temperatura. `Double` é armazenado via `toBits()`/`fromBits()`.
- **Tela imersiva:** `MainActivity` usa `enableEdgeToEdge()` e oculta as barras do sistema, aplicando padding pelos *insets*.
- **Splash:** tema `Theme.WeatherFeed.Splash` com `windowSplashScreenAnimatedIcon` e transição para `Theme.WeatherFeed`.
- **Tema:** `Theme.Material3.DayNight.NoActionBar`, com variantes clara/escura e fundo inicial em gradiente.

---

## Integração contínua (CI)

O workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) roda em **todo Pull Request**:

1. Faz checkout do código;
2. Configura **JDK 17** (Temurin);
3. Cria o `local.properties` com a chave vinda do secret `WEATHER_API_KEY`;
4. Executa `./gradlew assembleDebug`.

### Configurando o secret

No GitHub, acesse **Settings → Secrets and variables → Actions → New repository secret** e crie:

| Nome | Valor |
|---|---|
| `WEATHER_API_KEY` | Sua chave do OpenWeatherMap |

Sem esse secret, o job de CI falha na etapa de build.

---

## Solução de problemas

| Problema | Causa provável | Solução |
|---|---|---|
| `WEATHER_API_KEY não encontrada no local.properties` | Chave ausente | Adicione `WEATHER_API_KEY=...` na raiz do projeto |
| Erro `401 Unauthorized` | Chave inválida ou ainda não ativada | Verifique a chave e aguarde alguns minutos após criar |
| "Erro de conexão" | Sem internet ou API indisponível | Verifique a rede e tente novamente |
| Localização não carrega | Permissão negada ou GPS desligado | Conceda a permissão nas configurações e ative a localização |
| Emulador sem localização | Localização simulada não definida | Use os controles de localização do emulador (Extended Controls → Location) |
| Build falha por versão de Java | JDK antigo | Configure um JDK 17+ no Android Studio (`File → Settings → Build Tools → Gradle`) |
| Dependência do design system não resolve | JitPack indisponível | Verifique a conexão e se `https://jitpack.io` está em `settings.gradle.kts` |
| Previsão mostra "no location" | Nenhuma coordenada salva | Abra a aba **Clima** e permita a localização, ou busque uma cidade |

---

## Como contribuir

1. Crie uma branch a partir de `master` seguindo o padrão do repositório:
   - `feature/nome-da-feature`
   - `fix/nome-do-ajuste`
2. Faça commits claros e focados.
3. Rode o build localmente (`./gradlew assembleDebug`).
4. Abra um **Pull Request** preenchendo o template em [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).
5. Aguarde o CI (GitHub Actions) ficar verde.

---

## Licença

Este repositório ainda não possui um arquivo de licença. O **WeatherFeed Design System** utilizado é distribuído sob a licença MIT por [veronezzi](https://github.com/veronezzi).
