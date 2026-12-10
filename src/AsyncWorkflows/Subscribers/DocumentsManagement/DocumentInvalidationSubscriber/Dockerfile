# syntax=docker/dockerfile:1.7
# Build from the repository root:
#   docker build -f src/AsyncWorkflows/Subscribers/DocumentsManagement/DocumentInvalidationSubscriber/Dockerfile -t ewp/document-invalidation-subscriber .

# ┌─ :: ARCHITECTURE + SECURITY :: Document invalidation subscriber container image ────────────────
# │ Why : A Kafka worker holds a Kafka identity and an M2M client of its own; its image must carry
# │       neither, and be as small and locked down as the APIs'.
# │ How : Same pattern as the APIs: SDK stage publishes, chiseled non-root ASP.NET runtime runs it
# │       (the worker serves /health/* and /metrics from Kestrel on Health:Urls - all interfaces on
# │       8080 here). Kafka password from the environment; the worker's client and DPoP keys and
# │       the Kafka trust root are mounted files (<Section>__ClientKey__Path, __DPoPKey__Path,
# │       Kafka__SslCaLocation).
# │ Ref : doc/Containers.md | OWASP A05, A08 | CIS Docker Benchmark 4.1
# └─────────────────────────────────────────────────────────────────────────────────────────────────

FROM mcr.microsoft.com/dotnet/sdk:10.0.405-noble@sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd AS build
WORKDIR /src

# Restore from the project files alone (layer reused until a project file changes).
COPY Directory.Build.props ./
COPY src/AsyncWorkflows/Infrastructure/Kafka/EnterpriseWebPlatform.BSS.AsyncWorkflows.Infrastructure.Kafka.csproj src/AsyncWorkflows/Infrastructure/Kafka/
COPY src/AsyncWorkflows/Infrastructure/Subscribers/EnterpriseWebPlatform.BSS.AsyncWorkflows.Infrastructure.Subscribers.csproj src/AsyncWorkflows/Infrastructure/Subscribers/
COPY src/Common/Observability/EnterpriseWebPlatform.Common.Observability.csproj src/Common/Observability/
COPY src/AsyncWorkflows/Subscribers/DocumentsManagement/DocumentInvalidationSubscriber/DocumentInvalidationSubscriber.csproj src/AsyncWorkflows/Subscribers/DocumentsManagement/DocumentInvalidationSubscriber/
RUN dotnet restore src/AsyncWorkflows/Subscribers/DocumentsManagement/DocumentInvalidationSubscriber/DocumentInvalidationSubscriber.csproj --runtime linux-x64

COPY src/AsyncWorkflows/Infrastructure/Kafka/ src/AsyncWorkflows/Infrastructure/Kafka/
COPY src/AsyncWorkflows/Infrastructure/Subscribers/ src/AsyncWorkflows/Infrastructure/Subscribers/
COPY src/Common/Observability/ src/Common/Observability/
COPY src/AsyncWorkflows/Subscribers/DocumentsManagement/DocumentInvalidationSubscriber/ src/AsyncWorkflows/Subscribers/DocumentsManagement/DocumentInvalidationSubscriber/
RUN dotnet publish src/AsyncWorkflows/Subscribers/DocumentsManagement/DocumentInvalidationSubscriber/DocumentInvalidationSubscriber.csproj \
        --configuration Release --runtime linux-x64 --self-contained false --no-restore \
        --output /app -p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0.16-noble-chiseled-extra@sha256:ec3eec864c197dc642d95cb0c5439cf4c8b8b2d12a1de3d93438580f3dace63e AS runtime
WORKDIR /app

# Owned by root: the "app" user reads and runs the files but cannot change them.
COPY --from=build /app ./

# Health listener on every interface inside the container (appsettings.json: localhost only).
ENV Health__Urls=http://+:8080
EXPOSE 8080
# Numeric (1654), so Kubernetes runAsNonRoot can verify it.
USER $APP_UID

# No HEALTHCHECK: no shell or curl in the chiseled image; the orchestrator probes /health/*.
ENTRYPOINT ["dotnet", "EnterpriseWebPlatform.BSS.AsyncWorkflows.Subscribers.DocumentsManagement.DocumentInvalidationSubscriber.dll"]