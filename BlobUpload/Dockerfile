FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build 
WORKDIR /src
COPY BlobUpload.csproj .
RUN dotnet restore
COPY . .

RUN dotnet build "BlobUpload.csproj" -c Release -o /app/build

RUN dotnet publish -c release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --from=build /app .
ENTRYPOINT ["dotnet", "BlobUpload.dll"]

