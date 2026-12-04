# syntax=docker/dockerfile:1
# Inventory service: stock levels, the stock ledger, the outbox and the /hubs/stock SignalR hub (InventoryDb).
#
# Build from the repository root (the project references code outside its own folder):
#   docker build -f src/Services/Inventory/Inventory.Api/Dockerfile -t inventory-inventory-api .
#
# Listens on 8080 inside the container; docker compose publishes it on host port 5102.

# -- build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Project files first, so the restore layer is reused until a dependency changes.
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/InventorySystem.BuildingBlocks.Contracts.csproj src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/InventorySystem.BuildingBlocks.Messaging.csproj src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/InventorySystem.BuildingBlocks.Security.csproj   src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/
COPY src/Services/Inventory/Inventory.Api/Inventory.Api.csproj                       src/Services/Inventory/Inventory.Api/
COPY src/Services/Inventory/Inventory.Application/Inventory.Application.csproj       src/Services/Inventory/Inventory.Application/
COPY src/Services/Inventory/Inventory.Domain/Inventory.Domain.csproj                 src/Services/Inventory/Inventory.Domain/
COPY src/Services/Inventory/Inventory.Infrastructure/Inventory.Infrastructure.csproj src/Services/Inventory/Inventory.Infrastructure/
RUN dotnet restore src/Services/Inventory/Inventory.Api/Inventory.Api.csproj

# Then only the sources this app is built from.
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/ src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/ src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/  src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/
COPY src/Services/Inventory/ src/Services/Inventory/
RUN dotnet publish src/Services/Inventory/Inventory.Api/Inventory.Api.csproj \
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

ENTRYPOINT ["dotnet", "Inventory.Api.dll"]
