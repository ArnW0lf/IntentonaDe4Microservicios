# Etapa de build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["ServicioIdentidad/ServicioIdentidad.csproj", "ServicioIdentidad/"]
RUN dotnet restore "ServicioIdentidad/ServicioIdentidad.csproj"
COPY . .
WORKDIR "/src/ServicioIdentidad"
RUN dotnet build "ServicioIdentidad.csproj" -c Release -o /app/build

FROM build AS publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "ServicioIdentidad.dll"]