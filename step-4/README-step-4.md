# Step 4 — Key Vault z Multi-Environment

## Cel
Wdrożenie Azure Key Vault na poziomie subskrypcji z obsługą wielu środowisk (dev/test/prod), wraz z nadaniem uprawnień RBAC i zapisaniem sekretu.

## Czego się nauczysz
- `targetScope = 'subscription'` — deployment na poziomie subskrypcji
- Tworzenie Resource Group przez Bicep (nie manualnie przez `az group create`)
- `scope:` — kierowanie modułów do utworzonej Resource Group
- Pliki `.bicepparam` per środowisko — ten sam kod, różne konfiguracje
- `az deployment sub create` zamiast `az deployment group create`
- Nadawanie roli RBAC (`Key Vault Secrets Officer`) do Key Vault
- Zapisywanie sekretu do Key Vault przy pomocy `az keyvault secret set`

## Co tworzymy
- Resource Group (tworzona przez Bicep!)
- Key Vault (różne ustawienia bezpieczeństwa per środowisko)

## Deployment

### 1. Logowanie do Azure
```bash
az login
az account set --subscription "<twoja-subskrypcja>"
```

### 2. Deployment per środowisko

> **Best Practice:** Zawsze używaj `--name` z unikalnym identyfikatorem. Ułatwia to śledzenie historii deploymentów, debugowanie i rollback.
>
> Naming convention: `{scope}-{step}-{env}-{timestamp}` np. `sub-step-4-dev-20260222143052`

**DEV:**
```bash
az deployment sub create \
  --location westeurope \
  --template-file main.bicep \
  --parameters main.dev.bicepparam \
  --name "sub-step-4-dev-$(date +%Y%m%d%H%M%S)"
```

**PowerShell:**
```powershell
az deployment sub create `
  --location westeurope `
  --template-file main.bicep `
  --parameters main.dev.bicepparam `
  --name "sub-step-4-dev-$(Get-Date -Format 'yyyyMMddHHmmss')"
```

**TEST:**
```bash
az deployment sub create \
  --location westeurope \
  --template-file main.bicep \
  --parameters main.test.bicepparam \
  --name "sub-step-4-test-$(date +%Y%m%d%H%M%S)"
```

**PowerShell:**
```powershell
az deployment sub create `
  --location westeurope `
  --template-file main.bicep `
  --parameters main.test.bicepparam `
  --name "sub-step-4-test-$(Get-Date -Format 'yyyyMMddHHmmss')"
```

**PROD:**
```bash
az deployment sub create \
  --location westeurope \
  --template-file main.bicep \
  --parameters main.prod.bicepparam \
  --name "sub-step-4-prod-$(date +%Y%m%d%H%M%S)"
```

**PowerShell:**
```powershell
az deployment sub create `
  --location westeurope `
  --template-file main.bicep `
  --parameters main.prod.bicepparam `
  --name "sub-step-4-prod-$(Get-Date -Format 'yyyyMMddHHmmss')"
```

### 3. Nadanie uprawnień RBAC do Key Vault

Po utworzeniu Key Vault nadaj sobie rolę `Key Vault Secrets Officer`, aby móc zapisywać sekrety:

```bash
USER_ID=$(az ad signed-in-user show --query id -o tsv)
KV_NAME="kv-ws-step4-dev-001"

az role assignment create \
  --role "Key Vault Secrets Officer" \
  --assignee "$USER_ID" \
  --scope $(az keyvault show --name $KV_NAME --query id -o tsv)
```

**PowerShell:**
```powershell
$USER_ID = (az ad signed-in-user show --query id -o tsv)
$KV_NAME = "kv-ws-step4-dev-001"

az role assignment create `
  --role "Key Vault Secrets Officer" `
  --assignee $USER_ID `
  --scope $(az keyvault show --name $KV_NAME --query id -o tsv)
```

### 4. Zapisanie sekretu do Key Vault

```bash
KV_NAME="kv-ws-step4-dev-001"

# Wygeneruj losowe hasło i zapisz jako sekret
az keyvault secret set \
  --vault-name "$KV_NAME" \
  --name "database-password" \
  --value "$(openssl rand -base64 24)"
```

**PowerShell:**
```powershell
$KV_NAME = "kv-ws-step4-dev-001"

# Wygeneruj losowe hasło i zapisz jako sekret
$password = -join ((48..57) + (65..90) + (97..122) | Get-Random -Count 24 | ForEach-Object { [char]$_ })

az keyvault secret set `
  --vault-name $KV_NAME `
  --name "database-password" `
  --value $password
```

> **Uwaga:** przypisanie roli RBAC może potrzebować kilku minut na propagację, zanim `az keyvault secret set` zadziała.

### 5. Weryfikacja
```bash
# Lista Resource Groups
az group list --query "[?contains(name, 'workshop-step4')]" -o table

# Key Vault
az keyvault show --name kv-ws-step4-dev-001 --resource-group rg-workshop-step4-dev-we-001

# Lista sekretów
az keyvault secret list --vault-name kv-ws-step4-dev-001 --output table
```

### 6. Czyszczenie (opcjonalne)
```bash
az group delete --name rg-workshop-step4-dev-we-001 --yes --no-wait
az group delete --name rg-workshop-step4-test-we-001 --yes --no-wait
az group delete --name rg-workshop-step4-prod-we-001 --yes --no-wait
```

## Struktura
```
step-4/
  main.bicep                 # Subscription-scope deployment
  main.dev.bicepparam        # Parametry DEV
  main.test.bicepparam       # Parametry TEST
  main.prod.bicepparam       # Parametry PROD
  modules/
    resource-group/
      main.bicep             # targetScope = 'subscription'
    key-vault/
      main.bicep             # Key Vault z konfigurowalnymi ustawieniami bezpieczeństwa
```

## Różnice między środowiskami

| Parametr | DEV | TEST | PROD |
|----------|-----|------|------|
| `enablePurgeProtection` | false | - | - |
| `softDeleteRetentionDays` | 7 | - | - |
| `enableNetworkRules` | false | - | - |
| `allowedIpAddresses` | `['188.121.8.11']` | - | - |

## Kluczowe koncepcje

### targetScope = 'subscription'
```bicep
targetScope = 'subscription'  // Deployment na poziomie subskrypcji
```

### Scope dla modułów
```bicep
module vnet 'modules/virtual-network/main.bicep' = {
  name: 'vnet-deployment'
  scope: resourceGroup(resourceGroupName)  // Kieruj do RG
  params: { ... }
  dependsOn: [rg]  // Poczekaj na utworzenie RG
}
```

### Jeden kod, wiele środowisk
```bash
# Ten sam main.bicep, różne parametry
az deployment sub create --parameters main.dev.bicepparam
az deployment sub create --parameters main.prod.bicepparam
```
