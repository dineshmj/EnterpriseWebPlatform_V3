# syntax=docker/dockerfile:1.7
# Build from the repository root:
#   docker build -f src/Microservices/Audit/API/Dockerfile -t ewp/audit-api .

# ┌─ :: ARCHITECTURE + SECURITY :: Audit API container image ───────────────────────────────────────
# │ Why : The image is what runs in every environment: the same bytes everywhere, no secret inside,
# │       as little as possible for an attacker who gets in.
# │ How : Multi-stage: the SDK image restores and publishes; only the published output goes into a
# │       chiseled ASP.NET runtime (no shell, no package manager, non-root "app" 1654). Plain HTTP on
# │       8080; TLS ends at the ingress / service mesh. Settings and secrets come from the
# │       environment at run time (doc/Containers.md, run-time contract).
# │       Audit:Anchors:Directory must be a mounted, write-once volume (the signed checkpoints that
# │       anchor the audit chain outside its database); /app itself is read-only.
# │ Ref : doc/Containers.md | OWASP A05, A08 | CIS Docker Benchmark 4.1
# └─────────────────────────────────────────────────────────────────────────────────────────────────

FROM mcr.microsoft.com/dotnet/sdk:10.0.405-noble@sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd AS build
WORKDIR /src

# Restore from the project files alone (layer reused until a project file changes).
COPY Directory.Build.props ./
COPY src/AsyncWorkflows/Infrastructure/Kafka/EnterpriseWebPlatform.BSS.AsyncWorkflows.Infrastructure.Kafka.csproj src/AsyncWorkflows/Infrastructure/Kafka/
COPY src/AsyncWorkflows/Infrastructure/Subscribers/EnterpriseWebPlatform.BSS.AsyncWorkflows.Infrastructure.Subscribers.csproj src/AsyncWorkflows/Infrastructure/Subscribers/
COPY src/Common/Observability/EnterpriseWebPlatform.Common.Observability.csproj src/Common/Observability/
COPY src/Common/WebUtilities/EnterpriseWebPlatform.Common.WebUtilties.csproj src/Common/WebUtilities/
COPY src/Microservices/Audit/API/EnterpriseWebPlatform.Audit.Api.csproj src/Microservices/Audit/API/
RUN dotnet restore src/Microservices/Audit/API/EnterpriseWebPlatform.Audit.Api.csproj --runtime linux-x64

COPY src/AsyncWorkflows/Infrastructure/Kafka/ src/AsyncWorkflows/Infrastructure/Kafka/
COPY src/AsyncWorkflows/Infrastructure/Subscribers/ src/AsyncWorkflows/Infrastructure/Subscribers/
COPY src/Common/Observability/ src/Common/Observability/
COPY src/Common/WebUtilities/ src/Common/WebUtilities/
COPY src/Microservices/Audit/API/ src/Microservices/Audit/API/
RUN dotnet publish src/Microservices/Audit/API/EnterpriseWebPlatform.Audit.Api.csproj \
        --configuration Release --runtime linux-x64 --self-contained false --no-restore \
        --output /app -p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0.16-noble-chiseled-extra@sha256:ec3eec864c197dc642d95cb0c5439cf4c8b8b2d12a1de3d93438580f3dace63e AS runtime
WORKDIR /app

# Owned by root: the "app" user reads and runs the files but cannot change them.
COPY --from=build /app ./

ENV ASPNETCORE_HTTP_PORTS=8080
EXPOSE 8080
# Numeric (1654), so Kubernetes runAsNonRoot can verify it.
USER $APP_UID

# No HEALTHCHECK: no shell or curl in the chiseled image; the orchestrator probes /health/*.
ENTRYPOINT ["dotnet", "EnterpriseWebPlatform.Audit.Api.dll"]