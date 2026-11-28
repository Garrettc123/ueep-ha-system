# UEEP secure release gates

UEEP has **not** been independently certified or deployed as the advertised 8-service high-availability topology. This repository is a deployable candidate only. No production availability, throughput, recovery-time, or measured failover claims are established by its README.

## CI is intentionally non-deploying

The GitHub Actions workflow validates Python syntax and Compose interpolation, then builds the application image without publishing or deploying it. This prevents accidental PR-triggered production deployment, GitHub-hosted ephemeral "production", secret prints, or registry pushes.

## Required before an actual host rollout

1. Verify a dedicated persistent host/container orchestrator, DNS, trusted TLS termination, network segmentation, secured ingress and independent capacity/cost authorization. The existing Garcar additional Railway allowance is $25/month; this eight-service topology is **not** authorized to exceed it.
2. Configure two nonempty secrets **on the deployment host only**: `DB_PASSWORD` and `GF_SECURITY_ADMIN_PASSWORD`. Do not use or reuse sample passwords. Keep them out of Git, GitHub Actions logs, client code, and documentation. Both must be provided to Docker Compose before deployment; absence now fails closed.
3. Bind Postgres, Redis, three individual Flask ports, Prometheus and Grafana to the host loopback interface; put trusted TLS authentication and access policies in front of the remaining public Nginx ingress. Host loopback binding does **not** make a shared/public Docker host safe by itself.
4. Run `docker compose config --quiet` and `docker compose build` against reviewed, pinned images before rollout. Apply a tested, reversible deployment on a qualified host (never use a GitHub-hosted Actions runner as the production host).
5. In staging, verify `/health` and `/ready` return 503 when either Postgres or Redis is down, and 200 only when both are healthy. Verify app/API and DB credentials are not exposed on public ports. Prove restart, retained database state, observability, access control and rollback.
6. Record retained health and load-test results before making high-availability or throughput claims. An unreviewed production action (customer contact, charge, trade or paid inference) remains outside this service's scope.

## Safe release checks

```sh
python -m py_compile ueep_server.py
# Supply DB_PASSWORD and GF_SECURITY_ADMIN_PASSWORD through protected host config.
docker compose config --quiet
docker compose build app1
```

Do **not** run `docker compose down` against a live production database just to upgrade its application. Back up and verify restore before database changes.

## Runtime dependencies

- Postgres must be available with the `ueep_core` schema and the exact configured DB credential.
- Redis must be reachable on the private Compose network.
- The Flask app's readiness endpoint derives its outcome from the real dependency health checks; it no longer unconditionally returns 200.
- Metrics, dashboards, operator privileges and authenticated external automation need separate threat-model and access reviews.
