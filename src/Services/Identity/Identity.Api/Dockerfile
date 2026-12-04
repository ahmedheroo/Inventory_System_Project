# syntax=docker/dockerfile:1
# Identity service: accounts, roles and the JWTs the other services validate (IdentityDb).
#
# Build from the repository root (the project references code outside its own folder):
#   docker build -f src/Services/Identity/Identity.Api/Dockerfile -t inventory-identity-api .
#
# Listens on 8080 inside the container; docker compose publishes it on host port 5402.

# -- build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Project files first, so the restore layer is reused until a dependency changes.
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/InventorySystem.BuildingBlocks.Security.csproj src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/
COPY src/Services/Identity/Identity.Api/Identity.Api.csproj                       src/Services/Identity/Identity.Api/
COPY src/Services/Identity/Identity.Application/Identity.Application.csproj       src/Services/Identity/Identity.Application/
COPY src/Services/Identity/Identity.Domain/Identity.Domain.csproj                 src/Services/Identity/Identity.Domain/
COPY src/Services/Identity/Identity.Infrastructure/Identity.Infrastructure.csproj src/Services/Identity/Identity.Infrastructure/
RUN dotnet restore src/Services/Identity/Identity.Api/Identity.Api.csproj

# Then only the sources this app is built from.
COPY src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/ src/BuildingBlocks/InventorySystem.BuildingBlocks.Security/
COPY src/Services/Identity/ src/Services/Identity/
RUN dotnet publish src/Services/Identity/Identity.Api/Identity.Api.csproj \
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

ENTRYPOINT ["dotnet", "Identity.Api.dll"]
