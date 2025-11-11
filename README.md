# 🔐 Practical Entra ID Integration Samples

This repository provides practical examples of integrating Microsoft Entra ID (formerly Azure Active Directory) into various .NET applications. It demonstrates how to implement authentication and authorization using Entra ID across different scenarios.

## 📁 Project Structure

The repo includes the following sample projects:

- **DemoFunctionCallAPI**: Shows how to call a protected API from a client using Entra ID authentication.
- **DownstreamApiDemo**: Demonstrates how to acquire tokens and call downstream APIs securely.
- **VictorNetCoreApi**: A .NET Core API project configured with Entra ID authentication.

## 🧰 Technologies Used

- .NET Core / ASP.NET Core
- Microsoft Identity Platform (Entra ID)
- MSAL (Microsoft Authentication Library)
- Visual Studio / VS Code

## 🚀 Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/GiangHM/practical-entra-id.git
   ```
  
2. **Configure Entra ID**:
- Register your applications in the Azure Portal.
- Set up client IDs, tenant IDs, and redirect URIs.
- Update appsettings.json or environment variables with your Entra ID credentials.

3. **Run the samples**:
- Open each project in Visual Studio or VS Code.
- Restore NuGet packages and build the solution.
- Run the application and test authentication flows

## License

This project is licensed under the MIT License.

