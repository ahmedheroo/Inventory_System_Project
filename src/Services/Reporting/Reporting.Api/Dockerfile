# syntax=docker/dockerfile:1
# Reporting service: projects stock events into the report read model (ReportingDb).
#
# Build from the repository root (the project references code outside its own folder):
#   docker build -f src/Services/Reporting/Reporting.Api/Dockerfile -t inventory-reporting-api .
#
# Listens on 8080 inside the container; docker compose publishes it on host port 5312.

# -- build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Project files first, so the restore layer is reused until a dependency changes.
# (Reporting has no Domain project: its read model lives in Reporting.Application.)
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/InventorySystem.BuildingBlocks.Contracts.csproj src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/InventorySystem.BuildingBlocks.Messaging.csproj src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/
COPY src/Services/Reporting/Reporting.Api/Reporting.Api.csproj                       src/Services/Reporting/Reporting.Api/
COPY src/Services/Reporting/Reporting.Application/Reporting.Application.csproj       src/Services/Reporting/Reporting.Application/
COPY src/Services/Reporting/Reporting.Infrastructure/Reporting.Infrastructure.csproj src/Services/Reporting/Reporting.Infrastructure/
RUN dotnet restore src/Services/Reporting/Reporting.Api/Reporting.Api.csproj

# Then only the sources this app is built from.
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/ src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/ src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/
COPY src/Services/Reporting/ src/Services/Reporting/
RUN dotnet publish src/Services/Reporting/Reporting.Api/Reporting.Api.csproj \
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

HEALTHCHECK --interval=10s --timeout=5s --start-period=30s --retries=10 \
    CMD curl -fsS http://localhost:8080/health -o /dev/null || exit 1

ENTRYPOINT ["dotnet", "Reporting.Api.dll"]
