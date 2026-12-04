# syntax=docker/dockerfile:1
# Inventory.Web: the MVC console. Owns no data and references no other project.
#
# Build from the repository root (same context as the services, so compose treats all six alike):
#   docker build -f src/Inventory.Web/Dockerfile -t inventory-console .
#
# Listens on 8080 inside the container; docker compose publishes it on host port 5159.

# -- build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Project file first, so the restore layer is reused until a dependency changes.
COPY src/Inventory.Web/Inventory.Web.csproj src/Inventory.Web/
RUN dotnet restore src/Inventory.Web/Inventory.Web.csproj

COPY src/Inventory.Web/ src/Inventory.Web/
RUN dotnet publish src/Inventory.Web/Inventory.Web.csproj \
        --configuration Release \
        --output /app \
        --no-restore \
        /p:UseAppHost=false

# -- runtime
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=build /app .

USER $APP_UID

ENV ASPNETCORE_HTTP_PORTS=8080 \
    DOTNET_RUNNING_IN_CONTAINER=true

EXPOSE 8080

# The console has no /health (it is a page, not a probe): it is healthy when the sign-in page answers.
HEALTHCHECK --interval=10s --timeout=5s --start-period=30s --retries=10 \
    CMD curl -fsS http://localhost:8080/sign-in -o /dev/null || exit 1

ENTRYPOINT ["dotnet", "Inventory.Web.dll"]
