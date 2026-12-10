# syntax=docker/dockerfile:1.7
# Build from the repository root:
#   docker build -f src/Shell/Dockerfile -t ewp/shell .

# ┌─ :: ARCHITECTURE + SECURITY :: Shell (host page + its BFF) container image ─────────────────────
# │ Why : The Shell is the page every staff member opens first: it frames the micro front ends,
# │       holds the browser's session and reads the menu. Its image must build the front end from
# │       source - never from a developer's local export - and carry no client secret or password.
# │ How : Three stages. (1) Node builds the Next.js static export from the committed lockfile
# │       (CompileAndExportBFFClients_V3.ps1 locally, without the copy to wwwroot). (2) The .NET
# │       SDK publishes the Shell with that export in wwwroot. (3) A chiseled, non-root ASP.NET
# │       runtime runs it on plain HTTP 8080; TLS ends at the ingress.
# │       ConnectionStrings__MenuDbConnection, ConnectionStrings__BffStateDbConnection and the
# │       origins (ShellOrigin, MfeOrigins, NotificationsApiBaseUrl) come from the environment;
# │       the private_key_jwt key (Oidc__ClientKey__*) is a file mounted at run time.
# │ Ref : doc/Containers.md | Features 2.3.3, 2.4.5 | OWASP A05, A08
# └────────────────────────────────────────────────────────────────────────────────────────────────

FROM node:24.23.0-trixie-slim@sha256:83079001d4ca6bf276035aa1c7b819b9542fc87a858a4fdc52ccc014bbf92143 AS client
ARG PNPM_VERSION=12.11.2

# ┌─ ARCH ───────────────────────────────────────────────────────────────────────────────────────────
# │ No environment's settings in the export: the Shell page gets the menu - with each MFE's
# │ address, from the menu database - from its own BFF at run time, so one image serves every
# │ environment.
# └──────────────────────────────────────────────────────────────────────────────────────────────────
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm install --global --ignore-scripts "pnpm@${PNPM_VERSION}"

WORKDIR /src/src/Shell/client-app
# ┌─ SEC ────────────────────────────────────────────────────────────────────────────────────────────
# │ Exactly the versions in pnpm-lock.yaml (with the overrides in pnpm-workspace.yaml); the
# │ build fails instead of resolving anything new.
# └──────────────────────────────────────────────────────────────────────────────────────────────────
COPY src/Shell/client-app/package.json \
     src/Shell/client-app/pnpm-lock.yaml \
     src/Shell/client-app/pnpm-workspace.yaml ./
RUN pnpm install --frozen-lockfile --ignore-scripts
COPY src/Shell/client-app/ ./
RUN pnpm run build

FROM mcr.microsoft.com/dotnet/sdk:10.0.405-noble@sha256:aff8e56307cc2389d1b07d60a2d9512402361d445be6e24630e1edf89ae50bcd AS build
WORKDIR /src

# Restore from the project files alone (layer reused until a project file changes).
COPY Directory.Build.props ./
COPY src/Common/WebUtilities/EnterpriseWebPlatform.Common.WebUtilties.csproj src/Common/WebUtilities/
COPY src/Common/Observability/EnterpriseWebPlatform.Common.Observability.csproj src/Common/Observability/
COPY src/Shell/EnterpriseWebPlatform.BSS.BFFWeb.csproj src/Shell/
RUN dotnet restore src/Shell/EnterpriseWebPlatform.BSS.BFFWeb.csproj --runtime linux-x64

COPY src/Common/WebUtilities/ src/Common/WebUtilities/
COPY src/Common/Observability/ src/Common/Observability/
COPY src/Shell/ src/Shell/
# The export goes where "pnpm run export" puts it locally; the Shell serves it with UseStaticFiles.
COPY --from=client /src/src/Shell/client-app/out/ src/Shell/wwwroot/
RUN dotnet publish src/Shell/EnterpriseWebPlatform.BSS.BFFWeb.csproj \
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
ENTRYPOINT ["dotnet", "EnterpriseWebPlatform.BSS.BFFWeb.dll"]