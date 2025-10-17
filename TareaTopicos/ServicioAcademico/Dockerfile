# Etapa de build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["ServicioAcademico/ServicioAcademico.csproj", "ServicioAcademico/"]
RUN dotnet restore "ServicioAcademico/ServicioAcademico.csproj"
COPY . .
WORKDIR "/src/ServicioAcademico"
RUN dotnet build "ServicioAcademico.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "ServicioAcademico.csproj" -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "ServicioAcademico.dll"]