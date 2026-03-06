# -----------------------------
# Stage 1: Base Runtime Image
# -----------------------------
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base

# Create non-root user for security
RUN addgroup --system appgroup \
    && adduser --system --ingroup appgroup appuser

WORKDIR /app

# Expose application port
EXPOSE 8080

# Switch to non-root user
USER appuser


# -----------------------------
# Stage 2: Build Environment
# -----------------------------
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src

# Copy csproj first for dependency caching
COPY ["MyApp.Api/MyApp.Api.csproj", "MyApp.Api/"]

# Restore dependencies
RUN dotnet restore "MyApp.Api/MyApp.Api.csproj"

# Copy remaining source code
COPY . .

WORKDIR "/src/MyApp.Api"

# Build application
RUN dotnet build "MyApp.Api.csproj" \
    -c Release \
    -o /app/build \
    /p:UseAppHost=false


# -----------------------------
# Stage 3: Publish Application
# -----------------------------
FROM build AS publish

RUN dotnet publish "MyApp.Api.csproj" \
    -c Release \
    -o /app/publish \
    /p:UseAppHost=false \
    /p:PublishTrimmed=true \
    /p:PublishReadyToRun=true


# -----------------------------
# Stage 4: Final Runtime Image
# -----------------------------
FROM base AS final

WORKDIR /app

# Copy published output
COPY --from=publish /app/publish .

# Health check for Kubernetes
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD curl --fail http://localhost:8080/health || exit 1

# Environment variables
ENV ASPNETCORE_URLS=http://+:8080 \
    DOTNET_RUNNING_IN_CONTAINER=true \
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false

# Entry point
ENTRYPOINT ["dotnet", "MyApp.Api.dll"]