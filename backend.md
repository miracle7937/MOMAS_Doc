# MOMAS Project Documentation

## Overview

MOMAS (Meter and Utility Management System) is a comprehensive Laravel-based web application designed for managing prepaid electricity meters, estate utilities, customer management, and payment processing. The system facilitates token generation, bill payments, transaction management, and provides both web admin interface and API endpoints for mobile applications.

## Project Information

- **Project Name**: momas-project
- **Framework**: Laravel 10.x
- **PHP Version**: 8.1 || ^8.2.5
- **License**: MIT
- **Database**: MySQL 8.0

## Technology Stack

### Backend
- **Laravel Framework** (^10.10)
- **Laravel Passport** (^12.0) - OAuth2 authentication
- **Laravel Sanctum** (^3.3) - API token authentication
- **Guzzle HTTP** (^7.2) - HTTP client for external API calls

### Payment Gateways
- **Flutterwave** (flutterwavedev/flutterwave-v3 ^1.0)
- **Paystack** (via custom integration)
- **Enkpay** (via custom integration)

### Security & Authentication
- **Google2FA** (pragmarx/google2fa ^8.0) - Two-factor authentication
- **QR Code Generation** (bacon/bacon-qr-code ^1.0, simplesoftwareio/simple-qrcode ^2.0)

### Data Management
- **Maatwebsite Excel** (^3.1) - Excel import/export functionality
- **Laravel Auditing** (owen-it/laravel-auditing ^13.7) - Activity logging

### Frontend
- **Vite** (^5.0.0) - Asset bundling
- **Axios** (^1.6.4) - HTTP client
- Bootstrap 5, jQuery, DataTables, ApexCharts, and other UI libraries

## Core Features

### 1. Meter Management
- Prepaid electricity meter registration and management
- Meter validation and search functionality
- Support for dual tariff meters
- KCT (Key Change Token) generation
- Meter token generation for electricity purchase
- Meter activation/deactivation

**Models**: `Meter`, `MeterToken`, `KctMeterToken`, `MeterRequest`

### 2. Estate Management
- Estate/property registration and configuration
- Estate-based tariff management
- Estate services management
- Utilities configuration per estate
- Estate onboarding workflow

**Models**: `Estate`, `EstateService`, `TarrifState`

### 3. Customer Management
- User/customer registration and authentication
- Customer profile management
- Customer import/export (Excel)
- Customer filtering and search
- Customer activation/deactivation

**Models**: `User`, `Customer`

### 4. Token Management
The system supports multiple types of meter tokens:

- **Standard Meter Tokens**: Regular electricity purchase tokens
- **Credit Tokens**: For credit-related operations
- **Compensation Tokens**: For compensation purposes
- **Tamper Tokens**: For meter tamper resolution
- **KCT Tokens**: Key Change Tokens for meter configuration
- **Clear Credit Tokens**: For clearing credit balances

**Models**: `Token`, `MeterToken`, `CreditToken`, `CompensationToken`, `TamperToken`, `KctToken`, `ClearcreditToken`

### 5. Payment Processing
- Multiple payment gateway integrations:
  - Flutterwave
  - Paystack
  - Enkpay
- Wallet funding
- Payment verification and webhook handling
- Transaction history and reporting
- Utility bill payments (arrears, utilities)

**Models**: `Transaction`, `Oldtransaction`, `UtilitiesPayment`, `VirtualAccountTransaction`

### 6. Utility Bills
- Airtime purchase
- Data bundle purchase
- Cable TV subscription (with plan management)
- Electricity token purchase
- Utility payment management

**Models**: `Bills`, `Utitlity`

### 7. Tariff Management
- Tariff configuration and pricing
- Estate-specific tariff settings
- Tariff history tracking
- NEPA and Generation tariff management
- Tariff state management

**Models**: `Tariff`, `TarrifState`, `TariffHistory`

### 8. Transaction Management
- Complete transaction history
- Transaction search and filtering
- Transaction reports
- Export functionality (Excel)
- Payment status tracking (complete/incomplete)

**Models**: `Transaction`, `Oldtransaction`

### 9. POS System
- Point of Sale terminal management
- Merchant management
- POS meter validation
- POS token purchase
- End-of-day (EOD) transaction reporting

**Models**: `Merchant`, `Terminal`, `PosTransaction`, `PosLog`

### 10. Access Control & Security
- Two-factor authentication (2FA) with Google Authenticator
- OAuth2 access tokens (Laravel Passport)
- Role-based access control
- API authentication middleware
- Access token management
- Activity auditing

**Models**: `OauthAccessToken`, `LoginSecurity`, `Audit`, `Auditlog`

### 11. Reporting & Analytics
- Transaction reports
- Meter reports
- Utility payment reports
- Audit logs
- Export capabilities (Excel format)

### 12. Asset & Transformer Management
- Asset registration and tracking
- Transformer management
- Asset-to-estate mapping

**Models**: `Asset`, `Transformer`

### 13. Organization Management
- Multi-organization support
- Organization configuration
- Percentage/commission settings

**Model**: `Organization`

## Project Structure

```
momas/
├── app/
│   ├── Console/
│   │   └── Commands/          # Artisan commands
│   ├── Exceptions/            # Exception handlers
│   ├── Exports/               # Excel export classes
│   │   ├── CustomerExport.php
│   │   ├── MeterExport.php
│   │   ├── MeterTransactionExport.php
│   │   └── UtilitiesPaymentsExport.php
│   ├── Http/
│   │   ├── Controllers/       # Application controllers (24 controllers)
│   │   └── Middleware/        # Custom middleware (14 middleware classes)
│   ├── Imports/               # Excel import classes
│   ├── Models/                # Eloquent models (50 models)
│   ├── Providers/             # Service providers
│   └── Services/              # Business logic services
├── config/                    # Configuration files
├── database/
│   ├── migrations/            # Database migrations
│   └── seeders/               # Database seeders
├── public/                    # Public assets
├── resources/
│   ├── views/                 # Blade templates (71 views)
│   ├── js/                    # JavaScript files
│   └── css/                   # Stylesheets
├── routes/
│   ├── web.php                # Web routes
│   └── api.php                # API routes
├── tests/                     # PHPUnit tests
└── docker/                    # Docker configuration
```

## Key Controllers

### Admin Controllers
- `Admin\AuthController` - Admin authentication and 2FA
- `Admin\DashboardController` - Admin dashboard and user management
- `Admin\EstateController` - Estate management
- `Admin\TariffController` - Tariff management
- `Admin\ExportController` - Data export functionality
- `Admin\CustomerImportController` - Customer import
- `Admin\MeterImportController` - Meter import

### Meter Controllers
- `Meter\MeterController` - Meter operations and token generation

### Transaction Controllers
- `Transaction\TransactionController` - Payment processing and transactions

### Token Controllers
- `Admin\TokenController` - Token generation and management

### Estate Controllers
- `Estate\EstateServiceController` - Estate services management

### Other Controllers
- `PosController` - POS system operations
- `Transformer\TransformerController` - Transformer management
- `AccessToken\AccessTokenController` - Access token management
- `AuditlogController` - Audit log management

## API Endpoints

### Authentication
- `POST /api/login` - User login
- `POST /api/register` - User registration
- `POST /api/reset-password` - Password reset
- `POST /api/validate-email` - Email validation
- `POST /api/check-email` - Email existence check

### Meter Operations
- `POST /api/validate` - Meter validation
- `POST /api/buy-meter` - Purchase meter token
- `POST /api/retry-meter` - Retry failed token generation
- `POST /api/request-meter` - Request meter addition
- `POST /api/reprint-token` - Reprint token
- `GET /api/get-token` - Retrieve token details
- `GET /api/vending-properties` - Get vending properties

### Estate Operations
- `GET /api/get-estate` - Get estates list
- `POST /api/generate-token` - Generate estate token
- `POST /api/approve-token` - Approve token request
- `GET /api/token-list` - Get token list

### Payment Operations
- `POST /api/pay` - Make payment
- `POST /api/fund_wallet` - Fund wallet
- `GET /api/get-transactions` - Get transaction history
- `POST /api/pay_arrears` - Pay utility arrears
- `POST /api/get-trx` - Get specific transaction

### Bills & Utilities
- `POST /api/buy-airtime` - Purchase airtime
- `POST /api/buy-data` - Purchase data bundle
- `POST /api/buy-cable` - Purchase cable subscription
- `GET /api/get-data` - Get data plans
- `GET /api/cable-plan` - Get cable plans

### POS Endpoints
- `POST /api/pos/validate` - POS meter validation
- `POST /api/pos/buy-token` - POS token purchase
- `POST /api/pos/retry-meter-token` - Retry POS token
- `GET /api/pos/eod` - End of day transactions

### Profile & Features
- `GET /api/getUser` - Get user details
- `POST /api/balance` - Get wallet balance
- `GET /api/features` - Get available features
- `GET /api/promotion` - Get promotions

## Web Admin Routes

All admin routes are prefixed with `/admin` and require authentication middleware.

Key admin routes include:
- Dashboard: `/admin/admin-dashboard`
- Users: `/admin/users-list`, `/admin/new-user`
- Customers: `/admin/customers`, `/admin/new-customer`
- Estates: `/admin/estate`, `/admin/new-estate`
- Meters: `/admin/meter-list`, `/admin/new-meter`
- Transactions: `/admin/report-transaction`
- Tariffs: `/admin/tariff-list`, `/admin/new-tariff`
- Tokens: `/admin/credit-token`, `/admin/compensation-token`, etc.
- Settings: `/admin/settings`

## Database Models

The application includes 50+ Eloquent models covering:
- User management (User, LoginSecurity)
- Meter management (Meter, MeterToken, MeterRequest)
- Token management (Token, CreditToken, CompensationToken, TamperToken, KctToken, ClearcreditToken)
- Estate management (Estate, EstateService)
- Transactions (Transaction, Oldtransaction, UtilitiesPayment)
- Tariffs (Tariff, TarrifState, TariffHistory)
- Payment processing (VirtualAccount, VirtualAccountTransaction)
- POS system (Merchant, Terminal, PosTransaction)
- Utilities (Utitlity)
- Audit & logging (Audit, Auditlog)

## Security Features

1. **Two-Factor Authentication (2FA)**
   - Google Authenticator integration
   - QR code generation for setup
   - 2FA verification middleware

2. **API Authentication**
   - Laravel Passport (OAuth2)
   - Laravel Sanctum (API tokens)
   - Access token management

3. **Password Security**
   - Secure password hashing
   - Password reset functionality
   - Email verification

4. **Audit Logging**
   - Comprehensive activity logging
   - Tariff change tracking
   - Utility payment audit trails

## Docker Support

The project includes Docker configuration for easy deployment:

```yaml
Services:
  - app (Laravel application) - Port 8080
  - db (MySQL 8.0) - Port 3307
  - phpmyadmin - Port 8081
```

To start the Docker environment:
```bash
docker-compose up -d
```

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd momas
   ```

2. **Install dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Environment configuration**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Database setup**
   ```bash
   php artisan migrate
   php artisan db:seed
   ```

5. **Passport setup** (for API authentication)
   ```bash
   php artisan passport:install
   ```

6. **Asset compilation**
   ```bash
   npm run dev
   # or for production
   npm run build
   ```

7. **Optimize application**
   ```bash
   php artisan optimize
   ```

## Export/Import Features

The application supports Excel-based data operations:

### Exports
- Customer export (`/export-customers`)
- Meter export (`/export-meters`)
- Meter transaction export (`/export-metertransactions`)
- Utilities payment export (`/export-utilities`)

### Imports
- Customer import (`/admin/import-users`)
- Meter import (`/admin/import-meters`)

## Payment Gateway Integration

### Flutterwave
- Payment initiation: `/pay-flutter`
- Payment verification: `/payment-check`
- Webhook handling

### Paystack
- Payment verification: `/paystack-check`
- Webhook handling

### Enkpay
- Payment verification: `/enkpay-payment`
- Webhook: `/enkpay_webhook`

## Testing

The project includes PHPUnit test structure:
- Feature tests: `tests/Feature/`
- Unit tests: `tests/Unit/`

Run tests:
```bash
php artisan test
```

## Documentation

The project includes generated API documentation in the `docs/` directory, accessible via `docs/index.html`.

## Development Tools

- **Laravel Tinker** - Interactive shell
- **Laravel Pint** - Code style fixer
- **Laravel Sail** - Docker development environment

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## Support & Contact

For support, refer to the application's support functionality available through the admin panel or API endpoints.

---

**Last Updated**: Generated documentation based on codebase structure
**Version**: 1.0.0
