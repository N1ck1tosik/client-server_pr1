# pr1

команды в терминале:   
dotnet --vesion  
dotnet --info // для проверки
dotnet new sln -n UdpTest  
dotnet new console -n UdpServer  
dotnet new console -n UdpClient  
dotnet slnx UdpTest.sln add UdpServer/UdpServer.csproj  
dotnet slnx UdpTest.sln add UdpClient/UdpClient.csproj  
dotnet sln UdpTest.slnx list //проверка     
dotnet build    
// тут добавляем еще один терминал  
dotnet run --project UdpServer // терминал 1    
dotnet run --project UdpClient // терминал 2    