# syntax=docker/dockerfile:1.7
# Build from the repository root:
#   docker build -f src/AsyncWorkflows/Subscribers/Accounts/AccountApplicationOpeningSubscriber/Dockerfile -t ewp/account-application-opening-subscriber .

# ┌─ :: ARCHITECTURE + SECURITY :: Account application opening subscriber container image ──────────
# │ Why : A Kafka worker holds a Kafka identity and an M2M client of its own; its image must carry
# │       neither, and be as small and locked down as the APIs'.
# │ How : Same pattern as the APIs: SDK stage publishes, chiseled non-root ASP.NET runtime runs it
# │       (the worker serves /health/* and /metrics from Kestrel on Health:Urls - all interfaces on
# │       8080 here). Kafka password from the environment; the worker's client and DPoP keys and
# │       the Kafka trust root are mounted files (<Section>__ClientKey__Path, __DPoPKey__Path,
# │       Kafka__SslCaLocation).
# │ Ref : doc/Containers.md | OWASP A05, A08 | CIS Docker Benchmark 4.1
# └─────────────────────────────────────────────────────────────────────────────────────────────────

FROM mcr.microsoft.com/dotnet/sdk:10.0.404-noble@sha256:cf3f65c82e25016f002204a1940137934f5a368b4fa7084b6b744b08a4832eff AS build
WORKDIR /src

# Restore from the project files alone (layer reused until a project file changes).
COPY Directory.Build.props ./
COPY src/AsyncWorkflows/Infrastructure/Kafka/EnterpriseWebPlatform.BSS.AsyncWorkflows.Infrastructure.Kafka.csproj src/AsyncWorkflows/Infrastructure/Kafka/
COPY src/AsyncWorkflows/Infrastructure/Subscribers/EnterpriseWebPlatform.BSS.AsyncWorkflows.Infrastructure.Subscribers.csproj src/AsyncWorkflows/Infrastructure/Subscribers/
COPY src/Common/Observability/EnterpriseWebPlatform.Common.Observability.csproj src/Common/Observability/
COPY src/AsyncWorkflows/Subscribers/Accounts/AccountApplicationOpeningSubscriber/AccountApplicationOpeningSubscriber.csproj src/AsyncWorkflows/Subscribers/Accounts/AccountApplicationOpeningSubscriber/
RUN dotnet restore src/AsyncWorkflows/Subscribers/Accounts/AccountApplicationOpeningSubscriber/AccountApplicationOpeningSubscriber.csproj --runtime linux-x64

COPY src/AsyncWorkflows/Infrastructure/Kafka/ src/AsyncWorkflows/Infrastructure/Kafka/
COPY src/AsyncWorkflows/Infrastructure/Subscribers/ src/AsyncWorkflows/Infrastructure/Subscribers/
COPY src/Common/Observability/ src/Common/Observability/
COPY src/AsyncWorkflows/Subscribers/Accounts/AccountApplicationOpeningSubscriber/ src/AsyncWorkflows/Subscribers/Accounts/AccountApplicationOpeningSubscriber/
RUN dotnet publish src/AsyncWorkflows/Subscribers/Accounts/AccountApplicationOpeningSubscriber/AccountApplicationOpeningSubscriber.csproj \
        --configuration Release --runtime linux-x64 --self-contained false --no-restore \
        --output /app -p:UseAppHost=false

FROM mcr.microsoft.com/dotnet/aspnet:10.0.15-noble-chiseled-extra@sha256:34effe1dcde0312696c4d45bcb8782f8b3f8dbc7b05510e4c80b3d7ba23252b6 AS runtime
WORKDIR /app

# Owned by root: the "app" user reads and runs the files but cannot change them.
COPY --from=build /app ./

# Health listener on every interface inside the container (appsettings.json: localhost only).
ENV Health__Urls=http://+:8080
EXPOSE 8080
# Numeric (1654), so Kubernetes runAsNonRoot can verify it.
USER $APP_UID

# No HEALTHCHECK: no shell or curl in the chiseled image; the orchestrator probes /health/*.
ENTRYPOINT ["dotnet", "EnterpriseWebPlatform.BSS.AsyncWorkflows.Subscribers.Accounts.AccountApplicationOpeningSubscriber.dll"]