<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hiero Enterprise Java · Production-grade Ledger Integration</title>
    <!-- Google Fonts & simple CSS reset -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: #f9fafc;
            color: #1e293b;
            line-height: 1.5;
        }

        /* container */
        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 2rem 1.5rem;
        }

        /* badges & header */
        .badge-group {
            display: flex;
            flex-wrap: wrap;
            gap: 0.75rem;
            margin-bottom: 1.5rem;
        }
        .badge {
            background: #eef2ff;
            color: #1e40af;
            padding: 0.25rem 0.85rem;
            border-radius: 40px;
            font-size: 0.85rem;
            font-weight: 500;
            text-decoration: none;
            transition: all 0.2s;
        }
        .badge:hover {
            background: #dbeafe;
            transform: translateY(-1px);
        }
        .badge-docs {
            background: #0f172a;
            color: white;
        }
        .badge-docs:hover {
            background: #1e293b;
        }
        .badge-gh {
            background: #1f2937;
            color: #f3f4f6;
        }

        h1 {
            font-size: 3rem;
            font-weight: 700;
            letter-spacing: -0.02em;
            background: linear-gradient(135deg, #0f2b3d, #1b4f6e, #0f2b3d);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            margin-bottom: 0.5rem;
        }
        .subhead {
            font-size: 1.2rem;
            color: #475569;
            border-left: 4px solid #2c7da0;
            padding-left: 1rem;
            margin-bottom: 2rem;
            font-weight: 400;
        }

        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
            margin: 2rem 0 2rem 0;
        }
        .card {
            background: white;
            border-radius: 1.5rem;
            padding: 1.5rem;
            box-shadow: 0 8px 20px rgba(0,0,0,0.02), 0 2px 6px rgba(0,0,0,0.05);
            transition: all 0.2s ease;
            border: 1px solid #e9edf2;
        }
        .card:hover {
            transform: translateY(-4px);
            box-shadow: 0 20px 30px -12px rgba(0,0,0,0.1);
            border-color: #cbd5e1;
        }
        .card-icon {
            font-size: 2rem;
            margin-bottom: 1rem;
        }
        .card h3 {
            font-weight: 600;
            font-size: 1.35rem;
            margin-bottom: 0.5rem;
        }
        .card p {
            color: #475569;
            font-size: 0.95rem;
        }

        .section {
            margin: 2.5rem 0 1.5rem 0;
            border-bottom: 2px solid #e2e8f0;
            padding-bottom: 0.5rem;
        }
        .section h2 {
            font-size: 1.8rem;
            font-weight: 600;
            display: inline-block;
            background: linear-gradient(120deg, #1e293b, #2d3e50);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
        }

        pre {
            background: #0f172a;
            color: #e2e8f0;
            padding: 1.25rem;
            border-radius: 1rem;
            overflow-x: auto;
            font-family: 'JetBrains Mono', 'Fira Code', monospace;
            font-size: 0.85rem;
            margin: 1rem 0;
            border: 1px solid #334155;
        }
        code {
            font-family: 'JetBrains Mono', monospace;
            background: #eef2ff;
            padding: 0.2rem 0.4rem;
            border-radius: 8px;
            font-size: 0.85rem;
            color: #0c4a6e;
        }
        pre code {
            background: transparent;
            padding: 0;
            color: inherit;
        }
        .two-col {
            display: flex;
            gap: 2rem;
            flex-wrap: wrap;
            margin: 1.5rem 0;
        }
        .col {
            flex: 1;
            min-width: 240px;
        }
        .service-list {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(240px,1fr));
            gap: 0.6rem;
            margin-top: 1rem;
        }
        .service-item {
            background: #f8fafc;
            border-radius: 1rem;
            padding: 0.6rem 1rem;
            font-size: 0.9rem;
            font-weight: 500;
            border-left: 3px solid #2c7da0;
        }
        .btn {
            display: inline-block;
            background: #1e293b;
            color: white;
            border-radius: 40px;
            padding: 0.5rem 1.2rem;
            text-decoration: none;
            font-weight: 500;
            transition: 0.2s;
        }
        .btn-outline {
            background: transparent;
            border: 1px solid #cbd5e1;
            color: #1e293b;
        }
        .btn-outline:hover {
            background: #f1f5f9;
        }
        hr {
            margin: 2rem 0;
            border: none;
            border-top: 1px solid #e2e8f0;
        }
        footer {
            text-align: center;
            margin-top: 3rem;
            padding-top: 1.5rem;
            border-top: 1px solid #e2e8f0;
            color: #64748b;
            font-size: 0.85rem;
        }
        @media (max-width: 700px) {
            h1 { font-size: 2.2rem; }
            .container { padding: 1.5rem; }
        }
        .highlight {
            background: linear-gradient(120deg, #e0f2fe 0%, #f1f5f9 80%);
            border-radius: 1rem;
            padding: 1.25rem;
        }
    </style>
</head>
<body>
<div class="container">
    <!-- Top badge row -->
    <div class="badge-group">
        <span class="badge">✅ Build Status</span>
        <span class="badge">📄 License: Apache 2.0</span>
        <a href="#" class="badge badge-docs">📚 Documentation →</a>
        <a href="#" class="badge badge-gh">🐙 GitHub · Issues & PRs</a>
    </div>

    <!-- Hero -->
    <h1>Hiero Enterprise Java</h1>
    <div class="subhead">
        Production‑ready Java modules + managed services for Hiero‑compatible ledger networks.<br>
        Seamless Spring Boot &amp; MicroProfile (Quarkus) integrations.
    </div>

    <!-- quick feature cards -->
    <div class="card-grid">
        <div class="card">
            <div class="card-icon">⚡</div>
            <h3>Opinionated APIs</h3>
            <p>Accounts, files, tokens, NFTs, smart contracts — high‑level operations with minimal boilerplate.</p>
        </div>
        <div class="card">
            <div class="card-icon">🔌</div>
            <h3>Spring &amp; MicroProfile</h3>
            <p>Auto‑configured clients, seamless CDI injection, and native support for Quarkus & Spring Boot.</p>
        </div>
        <div class="card">
            <div class="card-icon">🪞</div>
            <h3>Mirror Node Repositories</h3>
            <p>Query accounts, transactions, NFTs with repository-style patterns — ideal for analytics & dashboards.</p>
        </div>
        <div class="card">
            <div class="card-icon">🔐</div>
            <h3>Low‑level Protocol Client</h3>
            <p>Raw access for advanced use cases, while keeping sync-by-default simplicity with async options.</p>
        </div>
    </div>

    <!-- audience + quick links -->
    <div class="highlight" style="margin-bottom: 2rem;">
        <div style="display: flex; justify-content: space-between; flex-wrap: wrap; gap: 1rem; align-items: center;">
            <div><strong>🎯 Audience</strong><br>Java developers building on Hiero networks · Architects evaluating ledger SDKs · Open‑source contributors</div>
            <div><strong>🔗 Quick links</strong><br>
                <a href="#" style="margin-right: 1rem;">📖 Full docs →</a>
                <a href="#" style="margin-right: 1rem;">🧪 Spring sample →</a>
                <a href="#">⚙️ MicroProfile sample →</a>
            </div>
        </div>
    </div>

    <!-- Getting started -->
    <div class="section"><h2>🚀 Getting started</h2></div>
    <p><strong>Prerequisites:</strong> Java 11+ · (optional) Docker · Maven wrapper included (<code>./mvnw</code>)</p>
    <div class="two-col">
        <div class="col">
            <h3>📦 Spring Boot dependency</h3>
            <pre><code>&lt;dependency&gt;
  &lt;groupId&gt;org.hiero&lt;/groupId&gt;
  &lt;artifactId&gt;hiero-enterprise-spring&lt;/artifactId&gt;
  &lt;version&gt;0.8.0&lt;/version&gt;
&lt;/dependency&gt;</code></pre>
        </div>
        <div class="col">
            <h3>📦 MicroProfile / Quarkus</h3>
            <pre><code>&lt;dependency&gt;
  &lt;groupId&gt;org.hiero&lt;/groupId&gt;
  &lt;artifactId&gt;hiero-enterprise-microprofile&lt;/artifactId&gt;
  &lt;version&gt;0.8.0&lt;/version&gt;
&lt;/dependency&gt;</code></pre>
        </div>
    </div>
    <p><em>Note: groupId & package names are migrating from Hedera → Hiero. Check release notes for the latest version.</em></p>

    <!-- Configuration -->
    <div class="section"><h2>🔧 Configuration (explicit)</h2></div>
    <p>Requires an <strong>operator account</strong> — credentials via <code>application.properties</code> or environment variables.</p>
    <div class="two-col">
        <div class="col">
            <h4>application.properties (Spring)</h4>
            <pre><code>spring.hiero.accountId=0.0.53854625
spring.hiero.privateKey=2130020100... (DER-ECDSA)
spring.hiero.network=hedera-testnet</code></pre>
        </div>
        <div class="col">
            <h4>Environment variables (CI/CD)</h4>
            <pre><code>export HEDERA_ACCOUNT_ID=0.0.3447271
export HEDERA_PRIVATE_KEY=213002...
export HEDERA_NETWORK=testnet</code></pre>
        </div>
    </div>
    <p>✅ <strong>Key format</strong>: DER-encoded ECDSA private key (from Hedera portal). Additional formats coming with Hiero SDK migration.</p>

    <!-- usage examples -->
    <div class="section"><h2>📘 Usage examples</h2></div>
    <h3>Spring Boot – enable & inject</h3>
    <pre><code>@SpringBootApplication
@EnableHiero   // activates all clients
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

@Service
public class FileReaderService {
    @Autowired
    private FileClient fileClient;

    public String readFile(String fileIdStr) {
        FileId fileId = FileId.of(fileIdStr);
        byte[] content = fileClient.readFile(fileId);
        return new String(content, StandardCharsets.UTF_8);
    }
}</code></pre>
    <h3 style="margin-top: 1rem;">MicroProfile / Quarkus</h3>
    <pre><code>@ApplicationScoped
public class TokenService {
    @Inject
    FungibleTokenClient tokenClient;

    public String createToken(String name, String symbol) {
        return tokenClient.createFungibleToken(name, symbol, 100_000);
    }
}</code></pre>
    <p>👉 Check the sample modules: <code>hiero-enterprise-spring-sample</code> & <code>hiero-enterprise-microprofile-sample</code> for full REST endpoints.</p>

    <!-- managed services (core components) -->
    <div class="section"><h2>📦 Managed services — explicit list</h2></div>
    <div class="service-list">
        <div class="service-item">🔹 HieroContext – network config & operator credentials</div>
        <div class="service-item">👤 AccountClient – balances, create/update accounts</div>
        <div class="service-item">📄 FileClient – upload, read, update ledger files</div>
        <div class="service-item">🪙 FungibleTokenClient – create, transfer, supply management</div>
        <div class="service-item">🖼️ NftClient – mint, transfer, query NFTs</div>
        <div class="service-item">📜 SmartContractClient – deploy, call, query contract state</div>
        <div class="service-item">✅ ContractVerificationClient – bytecode verification</div>
        <div class="service-item">🪞 AccountRepository (mirror) – account queries via mirror node</div>
        <div class="service-item">🔁 TransactionRepository – history & details</div>
        <div class="service-item">🏷️ NftRepository – metadata & ownership</div>
        <div class="service-item">🌐 NetworkRepository – mirror node network info</div>
        <div class="service-item">⚙️ ProtocolLayerClient – raw protocol access</div>
        <div class="service-item">🌊 MirrorNodeClient – generic HTTP mirror queries</div>
    </div>

    <!-- build and test -->
    <div class="section"><h2>🛠️ Build & test</h2></div>
    <pre><code>./mvnw verify</code></pre>
    <p><strong>Running tests against live network:</strong> export credentials (HEDERA_ACCOUNT_ID, HEDERA_PRIVATE_KEY, HEDERA_NETWORK). Integration tests will automatically target the network.</p>
    <pre><code>export HEDERA_ACCOUNT_ID=0.0.123456
export HEDERA_PRIVATE_KEY=302e020100...
export HEDERA_NETWORK=testnet
./mvnw -pl hiero-enterprise-spring test</code></pre>
    <div class="highlight" style="margin-top: 1rem;">
        🔒 <strong>Security note:</strong> Never commit private keys or .env files. Use secret managers or CI masked variables. The repo .gitignore excludes local secrets.
    </div>

    <!-- repository contents (transparent) -->
    <div class="section"><h2>📁 Repository structure</h2></div>
    <div style="background:#1e293b; color:#e2e8f0; border-radius: 1rem; padding: 1rem; font-family: monospace; font-size: 0.85rem;">
        📂 hiero-enterprise-java/<br>
        ├── 📘 README.md · LICENSE (Apache 2.0)<br>
        ├── 📁 docs/               → detailed documentation + ADRs<br>
        ├── 🍃 hiero-enterprise-spring/      → Spring integration module<br>
        ├── ☕ hiero-enterprise-microprofile/ → Quarkus / MP module<br>
        ├── 🧪 hiero-enterprise-spring-sample/<br>
        ├── 🧪 hiero-enterprise-microprofile-sample/<br>
        ├── pom.xml · mvnw · .github/ (CI, issue templates)<br>
        └── .env (sample, ignored) → local credentials for tests
    </div>

    <!-- community & contributing -->
    <div class="section"><h2>🤝 Contributing & open source</h2></div>
    <p>We follow a clear contributor workflow: <strong>open an issue → fork → topic branch → tests → PR</strong>. Keep PRs small and focused.</p>
    <div class="two-col">
        <div class="col">
            <h4>✨ Community signals</h4>
            <ul style="margin-left: 1.2rem;">
                <li>✅ CI status badge (GitHub Actions)</li>
                <li>📊 Test coverage (Codecov ready)</li>
                <li>📝 CONTRIBUTING.md + CODE_OF_CONDUCT.md</li>
                <li>🗺️ Roadmap & CHANGELOG.md</li>
                <li>🧪 Quickstart + local test guide in each sample</li>
            </ul>
        </div>
        <div class="col">
            <h4>🔗 External samples & support</h4>
            <p>Real-world examples:<br>
            <a href="#">hendrikebbers/spring-hiero-sample</a><br>
            <a href="#">hendrikebbers/quarkus-hiero-sample</a><br><br>
            📧 <strong>Enterprise inquiries</strong>: open GitHub issue with "Enterprise Support" tag.</p>
        </div>
    </div>

    <!-- release & license -->
    <div class="section"><h2>📅 Releases & license</h2></div>
    <p><strong>Apache License 2.0</strong> – see <code>LICENSE</code> file. Releases are being automated under hiero-ledger organization; currently manual. Check docs for release notes and migration path from Hedera namespace.</p>
    <hr>
    <div style="display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 1rem;">
        <div>
            <span class="badge" style="background:#e6f7ec;">🔖 Version: 0.8.x (migration in progress)</span>
            <span class="badge">🏛️ Hiero Enterprise Java</span>
        </div>
        <div>
            <a href="#" class="btn">📚 Full Documentation →</a>
            <a href="#" class="btn btn-outline">⭐ Star on GitHub</a>
        </div>
    </div>
    <footer>
        © Hiero Enterprise Java – Part of the Hiero ecosystem. Built for enterprise ledger integration.<br>
        Issues? Feature request? <a href="#">Open a GitHub issue</a> · Security reports: see security policy in repository.
    </footer>
</div>
</body>
</html>
