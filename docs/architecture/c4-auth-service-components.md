graph LR
subgraph AuthService
API[API Layer]
UC_Login[Login UseCase]
UC_Register[Register UseCase]
UC_Validate[Validate Token UseCase]
RBAC[RBAC Engine]

        JWT[JWT Provider]
        ENC[Password Encoder]
        REPO_User[User Repository]
        REPO_Role[Role Repository]
    end

    API --> UC_Login
    API --> UC_Register
    API --> UC_Validate

    UC_Login --> REPO_User
    UC_Login --> ENC
    UC_Login --> JWT
    UC_Login --> RBAC

    UC_Register --> REPO_User
    UC_Register --> REPO_Role
    UC_Register --> ENC

    UC_Validate --> JWT
    UC_Validate --> RBAC

    REPO_User --> DB[(Auth Schema)]
    REPO_Role --> DB
