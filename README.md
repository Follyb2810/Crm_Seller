# Crm_Seller

src/
├── api/ # controllers, routes, DTOs
│ └── transactionController.ts
│
├── application/ # use cases, orchestrations
│ └── use-cases/
│ └── createTransaction.ts
│
├── domain/ # business logic (pure)
│ ├── entities/ # User, Wallet, Transaction, ...
│ ├── repositories/ # Interfaces (IUserRepository, ITransactionRepository, ...)
│ └── services/ # domain services (WalletService, FraudDetectionService)
│
├── infrastructure/ # implementations (db, external services)
│ ├── db/ # prisma client
│ └── repositories/ # PrismaRepository classes
│
├── contracts/ (optional) # if you want a separate layer for interfaces
│
└── index.ts # entrypoint
# crm_whatsap
