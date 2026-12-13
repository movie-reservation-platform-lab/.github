# Movie Reservation Platform Lab

Movie Reservation Platform Lab is an open-source learning platform for building
a small movie reservation system as a production-shaped service ecosystem.

## Current focus · Release one service independently

The demo runs six application containers in one shared ECS task. We are splitting them into six ECS services so a release of the recommendation API can leave the booking flow running. Each service will have its own CodePipeline V2 pipeline generated from a shared definition. CodeBuild will run the platform checks and the service’s own tests.

**First proof** — Release a healthy recommendation API to development without restarting the other five components. Then stop a faulty release, page its owner and verify recovery.

[Start with the ECS split](https://github.com/movie-reservation-platform-lab/movie-platform-infra/issues/102) · [See the current architecture](https://github.com/movie-reservation-platform-lab/.github/blob/main/docs/architecture/README.md) · [Review the experiment](https://github.com/movie-reservation-platform-lab/movie-platform-infra/pull/128)

<details>
<summary>Repositories and service ownership</summary>

## Repositories

- `golden-path-ecs-template`: migration source for the original reservation
  service, frontend demonstrator, ECS/CDK infrastructure, and platform
  documentation
- `movie-platform-infra`: standalone AWS CDK platform infrastructure
- `movie-platform-environments`: environment manifests, promotion gates, and
  delivery telemetry model
- `movie-reservation-service`: standalone NestJS/TypeScript reservation API
  extracted from `golden-path-ecs-template`
- `movie-reservation-web`: standalone Vite/React reservation frontend
- `movie-reservation-agent`: Python reservation agent
- `movie-reservation-mcp`: MCP wrapper for reservation API capabilities
- `movie-recommendation-service`: Rust/Axum recommendation API derived from the
  proven `axum_tools_random_api` demo branch
- `movie-recommendation-mcp`: MCP wrapper for recommendation API capabilities

</details>

## Request flow

```text
browser -> Python agent -> recommendation MCP -> Rust recommendation API
                        -> reservation MCP -> NestJS reservation API
```

Application CI publishes immutable artifacts. Infrastructure consumes pinned digests. The experiments used disposable environments. The full independent release exercise is still ahead.
