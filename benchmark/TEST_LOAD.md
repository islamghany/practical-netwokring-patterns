# Benchmark and Load Test

Load testing isn't just about pushing requests until things break. It's about simulating realistic usage patterns to extract measurable, repeatable data. That data anchors every optimization that follows.

## **vegeta**

**Language:** Go  
**Philosophy:** Constant rate load testing

**Key Features:**

- **Constant throughput**: Sends requests at a steady rate (e.g., 1000 req/s) regardless of server response time
- **Excellent for rate-based testing**: Perfect when you want to see "how does my server behave at exactly X requests/second?"
- **Simple CLI**: Easy to use with straightforward flags
- **Multiple output formats**: JSON, histograms, text reports
- **Can read targets from files**: Great for testing multiple endpoints

**Best for:**

- Rate-limited scenarios (testing at specific QPS)
- Understanding latency distribution at sustained rates
- Quick smoke tests
- CI/CD pipelines (simple to script)

**Example:**

```bash
echo "GET http://localhost:8080/fast" | vegeta attack -duration=30s -rate=1000 | vegeta report
```

---

## **wrk**

**Language:** C (with LuaJIT scripting)  
**Philosophy:** Maximum throughput with minimal overhead

**Key Features:**

- **Extremely fast**: Written in C, very low overhead
- **Connection-based**: Uses fixed number of connections and threads
- **Lua scripting**: Can write complex request patterns and logic
- **Minimal output**: Focuses on raw performance metrics
- **Single endpoint focus**: Typically tests one URL at a time

**Best for:**

- Stress testing (finding maximum throughput)
- Low-overhead benchmarking
- Custom request patterns via Lua scripts
- When you need blazing fast test client

**Example:**

```bash
wrk -t12 -c400 -d30s http://localhost:8080/fast
```

---

## **k6**

**Language:** Go (with JavaScript for test scripts)  
**Philosophy:** Modern developer-friendly load testing

**Key Features:**

- **JavaScript scripting**: Write tests in JS with powerful APIs
- **Multiple scenarios**: Can simulate complex user journeys
- **Checks and thresholds**: Built-in assertions and SLA validation
- **Metrics and analysis**: Rich metrics, tags, and custom metrics
- **Cloud integration**: Can run tests in k6 Cloud
- **Extensible**: Supports extensions and plugins
- **Lifecycle hooks**: Setup, teardown, stages

**Best for:**

- Complex scenarios (multi-step user flows)
- API testing with validation
- CI/CD with pass/fail criteria
- Teams familiar with JavaScript
- When you need detailed metrics and analysis

**Example:**

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export let options = {
  stages: [
    { duration: "30s", target: 100 },
    { duration: "1m", target: 1000 },
  ],
};

export default function () {
  let res = http.get("http://localhost:8080/fast");
  check(res, { "status is 200": (r) => r.status === 200 });
  sleep(1);
}
```

---

## **Quick Comparison Table**

| Feature            | vegeta             | wrk              | k6                |
| ------------------ | ------------------ | ---------------- | ----------------- |
| **Ease of Use**    | ⭐⭐⭐⭐⭐         | ⭐⭐⭐           | ⭐⭐⭐⭐          |
| **Performance**    | ⭐⭐⭐⭐           | ⭐⭐⭐⭐⭐       | ⭐⭐⭐⭐          |
| **Scripting**      | Limited            | Lua              | JavaScript        |
| **Rate Control**   | Constant rate      | Connection-based | Flexible          |
| **Reporting**      | Excellent          | Basic            | Excellent         |
| **Learning Curve** | Low                | Medium           | Medium            |
| **Use Case**       | Rate-based testing | Max throughput   | Complex scenarios |

---

## **For Your Benchmark Server**

Given the setup with `/fast`, `/slow`, and `/gc` endpoints.:

1. **vegeta** - Great for testing each endpoint at specific rates and comparing latency distributions
2. **k6** - Best if you want to test realistic patterns (e.g., 70% fast, 20% slow, 10% gc requests) with validation
3. **wrk** - Use when you want to find the absolute breaking point of your server
