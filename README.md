<h1 align="center">Jonathan Mark Mwigo</h1>
<h3 align="center">Senior Java Engineer · Backend Architect · Team Lead</h3>
<p align="center"><em>"Simplicity is prerequisite for reliability." — Edsger W. Dijkstra</em></p>

---

## 👨‍💻 `io.mwigo.profile.Engineer`

> A profile is just another class. Here's mine.

```java
package io.mwigo.profile;

import java.util.List;
import java.util.Set;
import java.util.concurrent.CompletableFuture;

/**
 * Senior Software Engineer · Backend Architect · Team Lead
 *
 * <p>I design and ship resilient, high-throughput systems.
 * I care about correctness, observability, and developer experience.</p>
 *
 * @author  Jonathan Mark Mwigo
 * @since   1.0.0
 * @version 21.0.0
 */
public final class Engineer implements BackendArchitect, TeamLeader, Mentor {

    private static final Engineer INSTANCE = new Engineer();

    // 🔭 Currently shipping
    private final String currentProject = "Apex ERP";

    // 👯 Open to collaboration
    private final Set<String> collaboration = Set.of(
        "Kotlin · Jetpack Compose",
        "Flutter",
        "Spring Boot",
        "JavaFX",
        "Rust backends"
    );

    // 🤝 Looking for help with
    private final String seekingHelp =
        "Optimizing Java applications for high-concurrency backend services";

    // 🌱 Currently learning
    private final List<String> learning = List.of(
        "Advanced Software Architectural Patterns",
        "Modern Java — Records, Sealed Types, Virtual Threads, Structured Concurrency"
    );

    // 💬 Ask me about
    private final Set<String> expertise = Set.of(
        "Scalable software systems",
        "Managing software teams",
        "Linux environments"
    );

    // ⚡ Off the clock
    private final List<String> offTerminal = List.of(
        "Artisan bread baking",
        "Poultry farm management"
    );

    private Engineer() {}

    public static Engineer getInstance() { return INSTANCE; }

    /**
     * Merge two engineering efforts into a single delivery pipeline.
     * Non-blocking, back-pressure aware, and idempotent.
     */
    public CompletableFuture<Delivery> collaborate(Engineer peer, Project project) {
        return project.merge(this, peer)
                      .thenApply(Delivery::of)
                      .exceptionally(Delivery::failed);
    }

    /**
     * Human fallback for anything not answered in code.
     */
    public String ask(String question) {
        return switch (question) {
            case "systems" -> "Start with boundaries. Then measure everything.";
            case "teams"   -> "Clarity beats cleverness. Every time.";
            case "linux"   -> "Read the man pages. Then read them again.";
            default        -> "Let's pair on it — open an issue.";
        };
    }

    public static void main(String[] args) {
        var me = Engineer.getInstance();
        System.out.printf("""
            Engineer  : Jonathan Mark Mwigo
            Shipping  : %s
            Need help : %s
            """, me.currentProject, me.seekingHelp);
    }
}
```

## ⚡ Signature — High-Concurrency Pipeline

> How I wire concurrent work: fork, join, fail-fast — no leaked threads, no orphaned tasks.

```java
/**
 * Structured concurrency (Java 21, preview).
 * Cancel-on-error by construction. O(1) coordination overhead.
 */
public Dashboard loadDashboard() throws InterruptedException, ExecutionException {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        var user    = scope.fork(() -> userService.current());
        var metrics = scope.fork(() -> metricsService.latest());
        var alerts  = scope.fork(() -> alertService.active());

        scope.join().throwIfFailed();

        return new Dashboard(user.get(), metrics.get(), alerts.get());
    }
}
```

## 🧭 Design Patterns I Reach For

```java
public enum Pattern {
    STRATEGY,        // pluggable algorithms — zero if-else
    FACTORY,         // construction without coupling
    BUILDER,         // immutable objects, readable call sites
    OBSERVER,        // event-driven decoupling
    CIRCUIT_BREAKER, // fail fast, recover gracefully
    CQRS,            // separate reads from writes at scale
    SAGA             // distributed transactions, one step at a time
}
```

## 🧱 Operating Principles

```java
public interface OperatingPrinciples {
    default String correctness() { return "Tests are the spec."; }
    default String performance() { return "Measure first. Then optimize."; }
    default String teams()       { return "Autonomy with alignment."; }
    default String delivery()    { return "Small batches. Fast feedback."; }
}
```

---

## 🛠️ Tech Stack

**Languages**
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Dart](https://img.shields.io/badge/dart-%230175C2.svg?style=for-the-badge&logo=dart&logoColor=white)
![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)
![Kotlin](https://img.shields.io/badge/kotlin-%237F52FF.svg?style=for-the-badge&logo=kotlin&logoColor=white)

**Frameworks & Runtimes**
![Spring](https://img.shields.io/badge/spring-%236DB33F.svg?style=for-the-badge&logo=spring&logoColor=white)
![JavaFX](https://img.shields.io/badge/javafx-%23FF0000.svg?style=for-the-badge&logo=javafx&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=Hibernate&logoColor=white)

**Data & Messaging**
![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/redis-%23DD0031.svg?style=for-the-badge&logo=redis&logoColor=white)
![ElasticSearch](https://img.shields.io/badge/-ElasticSearch-005571?style=for-the-badge&logo=elasticsearch)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/firebase-a08021?style=for-the-badge&logo=firebase&logoColor=ffcd34)

**Infrastructure & DevOps**
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/nginx-%23009639.svg?style=for-the-badge&logo=nginx&logoColor=white)
![Apache](https://img.shields.io/badge/apache-%23D42029.svg?style=for-the-badge&logo=apache&logoColor=white)
![Apache Tomcat](https://img.shields.io/badge/apache%20tomcat-%23F8DC75.svg?style=for-the-badge&logo=apache-tomcat&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A.svg?style=for-the-badge&logo=Gradle&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![GitLab](https://img.shields.io/badge/gitlab-%23181717.svg?style=for-the-badge&logo=gitlab&logoColor=white)

**Observability & Quality**
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=Prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/grafana-%23F46800.svg?style=for-the-badge&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-FFFFFF?&style=for-the-badge&logo=opentelemetry&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/-Swagger-%23Clojure?style=for-the-badge&logo=swagger&logoColor=white)
![Jira](https://img.shields.io/badge/jira-%230A0FFF.svg?style=for-the-badge&logo=jira&logoColor=white)

## 🌐 Socials

[![Bluesky](https://img.shields.io/badge/bluesky-0285FF?style=for-the-badge&logo=bluesky&logoColor=%23FFFFFF)](https://bsky.app/profile/mwigojm)
[![Behance](https://img.shields.io/badge/Behance-1769ff?logo=behance&logoColor=white)](https://behance.net/Jonathan%02Mark%02Mwigo)
[![Discord](https://img.shields.io/badge/Discord-%237289DA.svg?logo=discord&logoColor=white)](https://discord.gg/5583)
[![Facebook](https://img.shields.io/badge/Facebook-%231877F2.svg?logo=Facebook&logoColor=white)](https://facebook.com/Jonathan%02Mark%02Mwigo)
[![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://instagram.com/infinite_dev22)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/jonathan-mark-mwigo)
[![Medium](https://img.shields.io/badge/Medium-12100E?logo=medium&logoColor=white)](https://medium.com/@infinite%02dev)
[![Pinterest](https://img.shields.io/badge/Pinterest-%23E60023.svg?logo=Pinterest&logoColor=white)](https://pinterest.com/Infinite%02Colleect)
[![Quora](https://img.shields.io/badge/Quora-%23B92B27.svg?logo=Quora&logoColor=white)](https://quora.com/profile/Infinite-Dev22)
[![Reddit](https://img.shields.io/badge/Reddit-%23FF4500.svg?logo=Reddit&logoColor=white)](https://reddit.com/user/Frosty_Garden6755)
[![Stack Overflow](https://img.shields.io/badge/-Stackoverflow-FE7A16?logo=stack-overflow&logoColor=white)](https://stackoverflow.com/users/15981431)
[![TikTok](https://img.shields.io/badge/TikTok-%23000000.svg?logo=TikTok&logoColor=white)](https://tiktok.com/@infinite_dev22)
[![X](https://img.shields.io/badge/X-black.svg?logo=X&logoColor=white)](https://x.com/mwigojm)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?logo=YouTube&logoColor=white)](https://youtube.com/@nomard%02inc.)
[![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:mwigojm@gmail.com)

## 📊 GitHub Stats

![](https://github-readme-stats.shion.dev/api?username=infinite-dev22&theme=dark&hide_border=false&include_all_commits=true&count_private=true)

![](https://streak-stats.demolab.com/?user=infinite-dev22&theme=dark&hide_border=false)

![](https://github-readme-stats.shion.dev/api/top-langs/?username=infinite-dev22&theme=dark&hide_border=false&include_all_commits=true&count_private=true&layout=compact)

### ✍️ Random Dev Quote
![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)

## 🏆 GitHub Trophies
![](https://github-profile-trophy.vercel.app/?username=infinite-dev22&theme=radical&no-frame=false&no-bg=true&margin-w=4)

### 🔝 Top Contributed Repo
![](https://github-contributor-stats.vercel.app/api?username=infinite-dev22&limit=5&theme=dark&combine_all_yearly_contributions=true)

---
[![](https://komarev.com/ghpvc/?username=infinite-dev22&icon=0&color=0)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
