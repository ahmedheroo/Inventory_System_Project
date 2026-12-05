# -- build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/InventorySystem.BuildingBlocks.Contracts.csproj src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/InventorySystem.BuildingBlocks.Messaging.csproj src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/
COPY src/Services/Alert/Alert.Api/Alert.Api.csproj                       src/Services/Alert/Alert.Api/
COPY src/Services/Alert/Alert.Application/Alert.Application.csproj       src/Services/Alert/Alert.Application/
COPY src/Services/Alert/Alert.Domain/Alert.Domain.csproj                 src/Services/Alert/Alert.Domain/
COPY src/Services/Alert/Alert.Infrastructure/Alert.Infrastructure.csproj src/Services/Alert/Alert.Infrastructure/
RUN dotnet restore src/Services/Alert/Alert.Api/Alert.Api.csproj

COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/ src/BuildingBlocks/InventorySystem.BuildingBlocks.Contracts/
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/ src/BuildingBlocks/InventorySystem.BuildingBlocks.Messaging/
COPY src/Services/Alert/ src/Services/Alert/
RUN dotnet publish src/Services/Alert/Alert.Api/Alert.Api.csproj \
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

ENTRYPOINT ["dotnet", "Alert.Api.dll"]
