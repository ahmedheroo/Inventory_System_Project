# -- build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

COPY src/Services/Product/Product.Api/Product.Api.csproj                       src/Services/Product/Product.Api/
COPY src/Services/Product/Product.Application/Product.Application.csproj       src/Services/Product/Product.Application/
COPY src/Services/Product/Product.Domain/Product.Domain.csproj                 src/Services/Product/Product.Domain/
COPY src/Services/Product/Product.Infrastructure/Product.Infrastructure.csproj src/Services/Product/Product.Infrastructure/
RUN dotnet restore src/Services/Product/Product.Api/Product.Api.csproj

COPY src/Services/Product/ src/Services/Product/
RUN dotnet publish src/Services/Product/Product.Api/Product.Api.csproj \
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

ENTRYPOINT ["dotnet", "Product.Api.dll"]
