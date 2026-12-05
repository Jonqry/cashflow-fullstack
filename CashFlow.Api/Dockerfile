# Imagem da API em duas etapas: a primeira compila com o SDK, a segunda só roda.
# Assim a imagem final não leva o SDK nem o código-fonte, só o resultado do publish.

# ---------- Etapa 1: build ----------
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Copia só o .csproj e restaura os pacotes primeiro. Enquanto o .csproj não mudar,
# o Docker reaproveita esta camada do cache e não baixa os pacotes de novo.
COPY CashFlow.Api.csproj .
RUN dotnet restore

COPY . .
RUN dotnet publish -c Release -o /app/publish --no-restore

# ---------- Etapa 2: execução ----------
FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app

# Pasta do banco SQLite, que vira um volume no docker-compose para os dados sobreviverem ao container
RUN mkdir -p /app/data && chown "$APP_UID" /app/data

COPY --from=build /app/publish .

# Roda sem ser root (o usuário "app" já vem na imagem oficial do .NET)
USER $APP_UID

ENV ASPNETCORE_HTTP_PORTS=8080 \
    ConnectionStrings__Default="Data Source=/app/data/cashflow.db"
EXPOSE 8080

ENTRYPOINT ["dotnet", "CashFlow.Api.dll"]
