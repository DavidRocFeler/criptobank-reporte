# Informe de Análisis de Amenazas - KipuBankV3

**Preparación para Auditoría y Despliegue en Mainnet**

---

**Proyecto:** KipuBankV3  
**Versión:** 1.0.0  
**Red de Despliegue:** Sepolia Testnet → Ethereum Mainnet  
**Contrato Desplegado:** `0x93eE6A95B8cb80Caada598248138C5F6D5483217` (Sepolia)  
**Fecha:** Noviembre 2025  
**Autor:** David Roc Feler

---

## 📋 Tabla de Contenidos

1. [Descripción General del Protocolo](#1-descripción-general-del-protocolo)
2. [Evaluación de Madurez del Protocolo](#2-evaluación-de-madurez-del-protocolo)
3. [Vectores de Ataque y Modelo de Amenazas](#3-vectores-de-ataque-y-modelo-de-amenazas)
4. [Especificación de Invariantes](#4-especificación-de-invariantes)
5. [Impacto de Violaciones de Invariantes](#5-impacto-de-violaciones-de-invariantes)
6. [Recomendaciones de Validación](#6-recomendaciones-de-validación)
7. [Conclusión y Próximos Pasos](#7-conclusión-y-próximos-pasos)

---

## 1. Descripción General del Protocolo

### 1.1 Visión General

**KipuBankV3** es un sistema bancario DeFi que permite a los usuarios depositar múltiples criptoactivos (ETH, WBTC, DAI, etc.) y automáticamente convertirlos a USDC mediante Uniswap V2. El protocolo mantiene todos los balances de usuario en USDC, simplificando la contabilidad y proporcionando una unidad de cuenta estable.

### 1.2 Flujo Operacional

```
┌─────────────────────────────────────────────────────────────┐
│                    FLUJO DE DEPÓSITO                        │
└─────────────────────────────────────────────────────────────┘

1. Usuario aprueba tokens → KipuBankV3
2. Usuario llama depositToken(token, amount, minUSDCout)
3. Contrato transfiere tokens del usuario
4. Consulta precio en Chainlink (validación)
5. Ejecuta swap en Uniswap V2: Token → USDC
6. Valida slippage (máx 3%)
7. Verifica Bank Cap no excedido
8. Verifica límites diarios del usuario
9. Acredita USDC al balance del usuario
10. Emite evento Deposited()

┌─────────────────────────────────────────────────────────────┐
│                    FLUJO DE RETIRO                          │
└─────────────────────────────────────────────────────────────┘

1. Usuario llama withdrawUSDC(amount)
2. Verifica balance suficiente
3. Verifica límite diario de retiros
4. Actualiza estado (balance interno)
5. Transfiere USDC real al usuario
6. Emite evento Withdrawn()
```

### 1.3 Actores del Protocolo

| Rol | Permisos | Responsabilidades |
|-----|----------|-------------------|
| **ADMIN_ROLE** | Pausar/Despausar, Modificar Bank Cap, Emergency Withdraw | Gestión crítica del protocolo en emergencias |
| **OPERATOR_ROLE** | Agregar tokens soportados | Expansión controlada de activos aceptados |
| **RISK_MANAGER_ROLE** | Actualizar límites de tokens | Ajuste de parámetros de riesgo según condiciones de mercado |
| **Usuario** | Depositar, Retirar | Interacción con el protocolo para gestionar fondos |

### 1.4 Componentes Externos

- **Uniswap V2 Router** (`0xC532a74256D3Db42D0Bf7a0400fEFDbad7694008`): Ejecución de swaps
- **Chainlink Price Feeds** (ETH/USD: `0x694AA1769357215DE4FAC081bf1f309aDC325306`): Validación de precios
- **USDC Token** (`0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238`): Activo de liquidación

---

## 2. Evaluación de Madurez del Protocolo

### 2.1 Cobertura de Pruebas

#### Estado Actual: **60% - INSUFICIENTE** ⚠️

**Tests Implementados:**
- ✅ Tests de deployment
- ✅ Tests de depósito ETH
- ✅ Tests de retiro USDC
- ✅ Tests de bank cap
- ✅ Tests de límites diarios
- ✅ Tests de roles y permisos
- ✅ Tests de pausa de emergencia
- ✅ Fuzz tests básicos

**Tests Faltantes (CRÍTICOS):**
- ❌ Tests de manipulación de precios Oracle
- ❌ Tests de reentrancy con tokens ERC-777
- ❌ Tests de swap failures en Uniswap
- ❌ Tests de liquidez insuficiente en pools
- ❌ Tests de gas griefing
- ❌ Tests de front-running scenarios
- ❌ Tests de timestamp manipulation
- ❌ Integration tests con Uniswap V2 real
- ❌ Invariant tests con Echidna/Medusa

**Recomendación:** Alcanzar **95%+ de cobertura** con herramientas como `forge coverage`.

---

### 2.2 Métodos de Prueba

#### Implementados:
- ✅ **Unit Tests:** Funciones individuales aisladas
- ✅ **Integration Tests:** Flujos completos deposit→withdraw
- ✅ **Fuzz Tests:** Entradas aleatorias con Foundry

#### Faltantes (CRÍTICO):
- ❌ **Property-Based Testing:** Echidna/Medusa para invariantes
- ❌ **Formal Verification:** Probar matemáticamente propiedades críticas
- ❌ **Chaos Engineering:** Simular fallos de servicios externos (Chainlink down, Uniswap sin liquidez)
- ❌ **Stress Testing:** Cargas masivas, miles de usuarios simultáneos

---

### 2.3 Documentación

#### Estado Actual: **75% - ACEPTABLE** ✅

**Fortalezas:**
- ✅ NatSpec completo en funciones públicas
- ✅ README.md detallado con arquitectura
- ✅ Diagramas de flujo
- ✅ Instrucciones de despliegue

**Debilidades:**
- ⚠️ Falta documentación de decisiones de diseño críticas
- ⚠️ Sin runbook de respuesta a incidentes
- ⚠️ Sin documentación de procedimientos de upgrade (aunque no es upgradeable)
- ⚠️ Falta especificación formal de invariantes (se aborda en Sección 4)

**Recomendación:** Crear guía de respuesta a emergencias y especificación formal de invariantes.

---

### 2.4 Roles y Poderes de Actores

#### Análisis de Centralización:

**🚨 RIESGO CRÍTICO: Centralización en ADMIN_ROLE**

| Función Crítica | Rol Requerido | Riesgo |
|-----------------|---------------|--------|
| `emergencyPause()` | ADMIN | 🔴 **ALTO** - Puede denegar servicio |
| `emergencyWithdraw()` | ADMIN | 🔴 **CRÍTICO** - Puede robar fondos |
| `setGlobalBankCap()` | ADMIN | 🟡 **MEDIO** - Puede limitar operaciones |
| `supportToken()` | OPERATOR | 🟡 **MEDIO** - Puede agregar tokens maliciosos |

**Problemas Identificados:**

1. **Single Point of Failure:** Si la cuenta ADMIN es comprometida, el atacante puede:
   - Pausar el protocolo indefinidamente
   - Retirar todos los fondos con `emergencyWithdraw()`
   - Cambiar parámetros críticos

2. **Falta de Timelock:** Cambios críticos son instantáneos, sin período de gracia para que usuarios reaccionen.

3. **Sin Multi-Signature:** Operaciones críticas pueden ser ejecutadas por una sola cuenta.

**Recomendaciones Urgentes:**

```solidity
// IMPLEMENTAR:
1. Multi-sig wallet (Gnosis Safe) para ADMIN_ROLE
2. Timelock de 24-48h para cambios críticos
3. Límite en emergencyWithdraw() (no más del 10% por día)
4. Whitelist obligatoria para supportToken()
```

---

### 2.5 Invariantes (Preliminar)

**Ver Sección 4 para especificación completa.**

Los invariantes críticos identificados son:
1. Invariante de Solvencia
2. Invariante de Bank Cap
3. Invariante de Consistencia de Balances
4. Invariante de Límites Diarios
5. Invariante de Protección de Slippage

---

## 3. Vectores de Ataque y Modelo de Amenazas

### 3.1 Errores de Lógica de Negocio

#### **Ataque 1: Manipulación de Límites Diarios mediante Timestamp**

**Descripción:**  
El contrato usa `block.timestamp / 1 days` para resetear límites diarios. Los mineros pueden manipular `block.timestamp` hasta ±15 segundos, permitiendo a un atacante resetear límites antes de tiempo.

**Código Vulnerable:**

```solidity
function _resetDailyLimitsIfNeeded(address user) internal {
    UserDailyLimits storage limits = userDailyLimits[user];
    uint256 today = block.timestamp / 1 days; // ← VULNERABLE
    
    if (limits.lastActivityDate < today) {
        limits.depositsUSD = 0;
        limits.withdrawalsUSD = 0;
        limits.lastActivityDate = today;
    }
}
```

**Escenario de Ataque:**

1. Usuario deposita $9,999 (casi alcanza límite de $10k)
2. Espera hasta 23:59:45
3. Mina bloque con timestamp adelantado 15 segundos → nuevo día
4. Límite se resetea, puede depositar otros $9,999 en 30 segundos
5. Bypasea límites diarios

**Impacto:** 🟡 **MEDIO**  
- Usuario puede depositar/retirar el doble del límite permitido
- Rompe invariante de límites diarios

**Mitigación:**

```solidity
// Usar block.number en lugar de timestamp
uint256 public constant BLOCKS_PER_DAY = 7200; // ~24h en Ethereum

function _resetDailyLimitsIfNeeded(address user) internal {
    UserDailyLimits storage limits = userDailyLimits[user];
    uint256 currentDay = block.number / BLOCKS_PER_DAY; // ✅ SEGURO
    
    if (limits.lastActivityDate < currentDay) {
        limits.depositsUSD = 0;
        limits.withdrawalsUSD = 0;
        limits.lastActivityDate = currentDay;
    }
}
```

---

#### **Ataque 2: Bypass de Validación de Slippage en Paths Múltiples**

**Descripción:**  
La función `_swapTokenToUSDC()` intenta dos paths (Token→WETH→USDC y Token→USDC). Si el primer path falla la validación de slippage pero el segundo no, podría ejecutarse con parámetros inseguros.

**Código Vulnerable:**

```solidity
// Intenta path 1
try uniswapRouter.getAmountsOut(amount, path) returns (uint256[] memory expectedAmounts) {
    _validateSlippage(expectedAmounts[2], minUSDCout);
    // Ejecuta swap...
} catch {
    // Si falla, intenta path 2 sin re-validar slippage
    address[] memory directPath = new address[](2);
    // ...
}
```

**Escenario de Ataque:**

1. Atacante manipula liquidez del pool Token→WETH
2. Path 1 falla validación de slippage
3. Path 2 (directo) ejecuta con slippage mayor al permitido
4. Usuario recibe menos USDC del esperado

**Impacto:** 🟡 **MEDIO**  
- Pérdida de fondos por slippage excesivo

**Mitigación:**

```solidity
// Validar slippage en AMBOS paths
if (!swapSuccess) {
    address[] memory directPath = new address[](2);
    directPath[0] = token;
    directPath[1] = USDC;

    try uniswapRouter.getAmountsOut(amount, directPath) returns (
        uint256[] memory expectedAmounts
    ) {
        _validateSlippage(expectedAmounts[1], minUSDCout); // ✅ RE-VALIDAR
        // ...
    }
}
```

---

#### **Ataque 3: Stale Price Acceptance en Condiciones de Congestión**

**Descripción:**  
El threshold de `PRICE_STALE_THRESHOLD = 12 hours` es demasiado largo. En mercados volátiles, usar precios de hace 12 horas permite arbitraje.

**Código Vulnerable:**

```solidity
uint256 public constant PRICE_STALE_THRESHOLD = 12 hours; // ← MUY LARGO

function _updateTokenPrice(address token) internal {
    // ...
    if (block.timestamp - updatedAt > PRICE_STALE_THRESHOLD) {
        revert StalePrice();
    }
    // ...
}
```

**Escenario de Ataque:**

1. Chainlink oracle no actualiza por 11 horas (alta congestión red)
2. ETH baja 30% en ese período
3. Usuario deposita ETH usando precio obsoleto (30% más alto)
4. Recibe más USDC del que debería
5. Protocolo pierde fondos

**Impacto:** 🔴 **ALTO**  
- Pérdida financiera directa para el protocolo

**Mitigación:**

```solidity
// Reducir threshold a 1 hora
uint256 public constant PRICE_STALE_THRESHOLD = 1 hours; // ✅ MÁS SEGURO

// O mejor: validación cruzada con Uniswap TWAP
function _validatePrice(address token, uint256 amount) internal view {
    uint256 chainlinkPrice = getChainlinkPrice(token);
    uint256 uniswapTWAP = getUniswapTWAP(token); // Time-Weighted Average Price
    
    uint256 deviation = _calculateDeviation(chainlinkPrice, uniswapTWAP);
    require(deviation <= 5, "Price deviation too high");
}
```

---

### 3.2 Abuso de Supuestos del Protocolo

#### **Ataque 4: Flash Loan + Oracle Manipulation**

**Descripción:**  
Aunque el contrato usa Chainlink para validación, aún ejecuta swaps en Uniswap que pueden ser manipulados con flash loans.

**Escenario de Ataque:**

```solidity
// ATAQUE EN 1 TRANSACCIÓN:
1. Atacante toma flash loan de 50M USDC (Aave)
2. Compra masivamente ETH en Uniswap → sube precio 40%
3. Llama a depositETH() del KipuBank
   - Chainlink reporta precio "normal" de ETH
   - Uniswap tiene precio inflado 40%
   - Banco ejecuta swap y recibe 40% menos USDC
4. Atacante vende ETH, baja precio
5. Devuelve flash loan
6. Resultado: Banco pierde 40% en el swap
```

**Impacto:** 🔴 **CRÍTICO**  
- Pérdida masiva de fondos (potencialmente todo el Bank Cap)

**Mitigación Actual:**

```solidity
// ✅ Ya implementado: Validación de slippage
function _validateSlippage(uint256 expectedAmount, uint256 minAmount) internal pure {
    uint256 slippage = ((expectedAmount - minAmount) * BASIS_POINTS) / expectedAmount;
    
    if (slippage > MAX_SLIPPAGE_BPS) { // 3% máximo
        revert SlippageTooHigh();
    }
}
```

**Protección Adicional Recomendada:**

```solidity
// Validación cruzada Chainlink vs Uniswap
function _swapToUSDC(address token, uint256 amount) internal {
    uint256 chainlinkPrice = _getChainlinkPrice(token);
    uint256 uniswapPrice = _getUniswapPrice(token, amount);
    
    // Si hay más de 5% diferencia, hay manipulación
    uint256 deviation = _calculateDeviation(chainlinkPrice, uniswapPrice);
    require(deviation <= 500, "Price manipulation detected"); // 5% basis points
    
    // Solo entonces ejecutar swap
}
```

---

#### **Ataque 5: Token Malicioso con Transfer Hook (ERC-777)**

**Descripción:**  
Si un OPERATOR agrega un token ERC-777 malicioso, el hook `tokensReceived()` puede causar reentrancy.

**Código Vulnerable:**

```solidity
function depositToken(address token, uint256 amount, uint256 minUSDCout) 
    external nonReentrant // ✅ Protegido PERO...
{
    IERC20(token).safeTransferFrom(msg.sender, address(this), amount); // ← Hook aquí
    
    // Si token es ERC-777, llama tokensReceived() antes de continuar
    // Podría llamar a otras funciones del contrato
}
```

**Escenario de Ataque:**

1. OPERATOR (comprometido o malicioso) agrega token ERC-777 falso
2. Atacante deposita ese token
3. En el hook `tokensReceived()`, llama a `withdrawUSDC()` antes de que se complete `depositToken()`
4. Bypasea validaciones

**Impacto:** 🔴 **ALTO**  
- Robo de fondos vía reentrancy cross-function

**Mitigación:**

```solidity
// 1. Whitelist obligatoria de tokens verificados
mapping(address => bool) public verifiedTokens;

function supportToken(address token, ...) external onlyRole(OPERATOR_ROLE) {
    require(verifiedTokens[token], "Token must be verified first");
    // Solo tokens auditados previamente
}

// 2. Detección de ERC-777
function isERC777(address token) internal view returns (bool) {
    try IERC1820Registry(0x1820...).getInterfaceImplementer(
        token,
        keccak256("ERC777Token")
    ) returns (address impl) {
        return impl != address(0);
    } catch {
        return false;
    }
}

function supportToken(address token, ...) external {
    require(!isERC777(token), "ERC-777 not supported");
    // ...
}
```

---

### 3.3 Estrategias Económicas / Exploitativas

#### **Ataque 6: Sandwich Attack en Depósitos Grandes**

**Descripción:**  
Atacante ve en mempool un depósito grande de ETH → USDC, y ejecuta front-running + back-running para extraer valor.

**Escenario de Ataque:**

```
1. Usuario envía tx: depositETH(1000 ETH, minUSDC=2.8M)
2. Bot detecta tx en mempool
3. Bot envía tx con gas+1: Compra ETH en Uniswap → sube precio 2%
4. Tx del usuario se ejecuta con precio inflado → recibe 2.8M USDC (justo el mínimo)
5. Bot vende ETH → baja precio, obtiene ganancia
6. Usuario perdió 2% ($56k) que fue al bot
```

**Impacto:** 🟡 **MEDIO**  
- Pérdida de valor para usuarios (no para el protocolo)
- Mala experiencia de usuario

**Mitigación:**

```solidity
// 1. Usar Flashbots/MEV protection
// 2. Implementar commit-reveal scheme
mapping(bytes32 => PendingDeposit) public pendingDeposits;

struct PendingDeposit {
    address user;
    uint256 amount;
    uint256 minUSDCout;
    uint256 commitBlock;
}

function commitDeposit(bytes32 commitHash) external payable {
    pendingDeposits[commitHash] = PendingDeposit({
        user: msg.sender,
        amount: msg.value,
        minUSDCout: 0, // Se revela después
        commitBlock: block.number
    });
}

function revealDeposit(uint256 minUSDCout, bytes32 salt) external {
    bytes32 commitHash = keccak256(abi.encode(msg.sender, minUSDCout, salt));
    PendingDeposit memory deposit = pendingDeposits[commitHash];
    
    require(block.number > deposit.commitBlock + 1, "Wait 1 block");
    // Ejecutar depósito...
}
```

---

#### **Ataque 7: Bank Cap Griefing**

**Descripción:**  
Atacante deposita hasta casi llenar el Bank Cap, impidiendo que otros usuarios depositen.

**Escenario de Ataque:**

1. Bank Cap = 1M USDC
2. Atacante deposita 999,999 USDC
3. Otros usuarios no pueden depositar (solo queda $1 de espacio)
4. Atacante mantiene fondos, denegando servicio
5. Cuando necesite, retira y vuelve a depositar (bloquea a otros continuamente)

**Impacto:** 🟡 **MEDIO**  
- Denial of Service para usuarios legítimos
- Reduce utilidad del protocolo

**Mitigación:**

```solidity
// 1. Límite máximo por usuario
mapping(address => uint256) public totalDeposited;
uint256 public constant MAX_USER_DEPOSIT = 100_000e6; // 10% del cap

function _processDeposit(uint256 usdcReceived) internal {
    require(
        totalDeposited[msg.sender] + usdcReceived <= MAX_USER_DEPOSIT,
        "User deposit limit exceeded"
    );
    totalDeposited[msg.sender] += usdcReceived;
    // ...
}

// 2. Implementar sistema de prioridad / cola
// 3. Aumentar dinámicamente Bank Cap según demanda
```

---

### 3.4 Problemas de Permisos y Control de Acceso

#### **Ataque 8: Compromiso de ADMIN → Robo Total de Fondos**

**Descripción:**  
Si la cuenta ADMIN es comprometida (phishing, leak de private key, etc.), el atacante puede robar todos los fondos.

**Código Vulnerable:**

```solidity
function emergencyWithdraw(address token, address to)
    external
    onlyRole(ADMIN_ROLE) // ← Si ADMIN comprometido = game over
{
    if (token == address(0)) {
        payable(to).sendValue(address(this).balance);
    } else {
        IERC20(token).safeTransfer(to, IERC20(token).balanceOf(address(this)));
    }
}
```

**Escenario de Ataque:**

1. Atacante obtiene private key de ADMIN (phishing email)
2. Llama `emergencyWithdraw(USDC, attackerAddress)`
3. Roba todos los fondos del protocolo
4. Usuarios pierden todo

**Impacto:** 🔴 **CRÍTICO**  
- Pérdida total de fondos

**Mitigación URGENTE:**

```solidity
// 1. ADMIN debe ser un multi-sig (Gnosis Safe)
// Mínimo 3/5 firmas para ejecutar

// 2. Timelock de 48h para emergencyWithdraw
uint256 public withdrawalProposalTime;

function proposeEmergencyWithdraw() external onlyRole(ADMIN_ROLE) {
    withdrawalProposalTime = block.timestamp;
    emit EmergencyWithdrawProposed(block.timestamp + 48 hours);
}

function executeEmergencyWithdraw() external onlyRole(ADMIN_ROLE) {
    require(
        block.timestamp >= withdrawalProposalTime + 48 hours,
        "Timelock active"
    );
    // Ejecutar retiro...
}

// 3. Límite de retiro por día
uint256 public lastEmergencyWithdraw;
uint256 public constant MAX_EMERGENCY_WITHDRAW = 100_000e6; // 10% del cap

function emergencyWithdraw(address token, address to, uint256 amount) 
    external onlyRole(ADMIN_ROLE) 
{
    require(amount <= MAX_EMERGENCY_WITHDRAW, "Amount too high");
    require(
        block.timestamp > lastEmergencyWithdraw + 1 days,
        "Wait 24h between withdrawals"
    );
    lastEmergencyWithdraw = block.timestamp;
    // ...
}
```

---

#### **Ataque 9: OPERATOR Malicioso Agrega Token Scam**

**Descripción:**  
OPERATOR (interno malicioso o comprometido) agrega token falso con precio manipulado.

**Escenario de Ataque:**

1. OPERATOR agrega token "FakeUSDT" con precio feed falso
2. Atacante deposita 1M FakeUSDT (valor real = $0)
3. Contrato consulta precio feed falso → reporta $1M
4. Ejecuta "swap" (que falla o devuelve nada)
5. Contrato acredita $1M USDC al atacante
6. Atacante retira USDC real

**Impacto:** 🔴 **CRÍTICO**  
- Robo de fondos del protocolo

**Mitigación:**

```solidity
// 1. Whitelist verificada manualmente
mapping(address => bool) public verifiedTokens;

function supportToken(address token, ...) external onlyRole(OPERATOR_ROLE) {
    require(verifiedTokens[token], "Token not verified");
    // Solo admin puede verificar tokens
}

function verifyToken(address token) external onlyRole(ADMIN_ROLE) {
    // Después de auditoría del token
    verifiedTokens[token] = true;
}

// 2. Validar que price feed es oficial de Chainlink
function isChainlinkPriceFeed(address feed) internal view returns (bool) {
    // Verificar que es un contrato oficial de Chainlink
    // Consultar registry de Chainlink
}

// 3. Ejecutar swap REAL y validar output
function _swapToUSDC(address token, uint256 amount) internal returns (uint256) {
    uint256 balanceBefore = IERC20(USDC).balanceOf(address(this));
    
    // Ejecutar swap...
    
    uint256 balanceAfter = IERC20(USDC).balanceOf(address(this));
    uint256 actualReceived = balanceAfter - balanceBefore;
    
    // Validar que recibimos USDC real
    require(actualReceived > 0, "Swap failed");
    require(actualReceived >= minUSDCout, "Insufficient output");
    
    return actualReceived; // Usar valor REAL, no estimado
}
```

---

## 4. Especificación de Invariantes

### 4.1 Definición de Invariantes

Los invariantes son **propiedades matemáticas que deben mantenerse verdaderas en todo momento**, independientemente de las operaciones realizadas. Violar un invariante indica un bug crítico en el protocolo.

---

### 4.2 Invariante 1: Solvencia del Protocolo

**Formulación Matemática:**

```
∀ t: IERC20(USDC).balanceOf(address(this)) ≥ totalUSDCBalance
```

**Descripción en Lenguaje Natural:**

El saldo real de USDC en el contrato debe ser siempre mayor o igual a la suma de todos los balances internos de usuarios.

**Implementación para Testing:**

```solidity
function invariant_Solvency() public view {
    uint256 realBalance = IERC20(USDC).balanceOf(address(kipuBank));
    uint256 accountedBalance = kipuBank.totalUSDCBalance();
    
    assert(realBalance >= accountedBalance);
}
```

**Por qué es Crítico:**

Si se viola, significa que el contrato tiene menos USDC del que debe a los usuarios → **insolvencia** → no todos podrán retirar.

---

### 4.3 Invariante 2: Bank Cap

**Formulación Matemática:**

```
∀ t: totalUSDCBalance ≤ globalBankCap
```

**Descripción:**

El balance total de USDC almacenado nunca debe exceder el límite configurado del banco.

**Implementación para Testing:**

```solidity
function invariant_BankCap() public view {
    uint256 totalBalance = kipuBank.totalUSDCBalance();
    uint256 bankCap = kipuBank.globalBankCap();
    
    assert(totalBalance <= bankCap);
}
```

**Por qué es Crítico:**

Protege contra:
- Sobrecarga del sistema
- Riesgo de liquidez insuficiente
- Exposición excesiva a volatilidad del mercado

---

### 4.4 Invariante 3: Consistencia de Balances

**Formulación Matemática:**

```
∀ t: totalUSDCBalance == Σ(usdcBalances[user]) para todos los usuarios
```

**Descripción:**

El balance total global debe ser exactamente igual a la suma de todos los balances individuales de usuarios.

**Implementación para Testing:**

```solidity
function invariant_BalanceConsistency() public view {
    uint256 totalGlobal = kipuBank.totalUSDCBalance();
    
    // Sumar todos los balances individuales
    uint256 sumIndividual = 0;
    address[] memory users = getAllUsers(); // Función helper
    
    for (uint256 i = 0; i < users.length; i++) {
        sumIndividual += kipuBank.getUSDCBalance(users[i]);
    }
    
    assert(totalGlobal == sumIndividual);
}
```

**Por qué es Crítico:**

Si se viola:
- Contabilidad incorrecta
- Posible doble conteo o pérdida de fondos
- Usuarios podrían retirar más de lo que depositaron

---

### 4.5 Invariante 4: Límites Diarios

**Formulación Matemática:**

```
∀ user, ∀ t en mismo día:
  Σ(depósitos del día) ≤ MAX_DAILY_DEPOSIT
  Σ(retiros del día) ≤ MAX_DAILY_WITHDRAWAL
```

**Descripción:**

Ningún usuario debe poder superar los límites diarios de depósito ($10,000) o retiro ($5,000) en un período de 24 horas.

**Implementación para Testing:**

```solidity
function invariant_DailyLimits() public view {
    address testUser = address(0x123); // Usuario de prueba
    
    (uint256 depositsUsed, uint256 withdrawalsUsed,,) = 
        kipuBank.getUserDailyLimits(testUser);
    
    assert(depositsUsed <= 10_000e6);  // $10k USDC
    assert(withdrawalsUsed <= 5_000e6); // $5k USDC
}
```

**Por qué es Crítico:**

Previene:
- Lavado de dinero
- Uso abusivo del protocolo
- Evasión de controles regulatorios

---

### 4.6 Invariante 5: Protección de Slippage

**Formulación Matemática:**

```
∀ swap: |expectedOutput - actualOutput| / expectedOutput ≤ MAX_SLIPPAGE (3%)
```

**Descripción:**

La diferencia entre el output esperado y el output real de un swap nunca debe exceder el 3%.

**Implementación para Testing:**

```solidity
function invariant_SlippageProtection() public {
    // Simular swap y capturar eventos
    vm.recordLogs();
    
    kipuBank.depositETH{value: 1 ether}(minOutput);
    
    Vm.Log[] memory logs = vm.getRecordedLogs();
    
    // Extraer TokenSwapped event
    for (uint i = 0; i < logs.length; i++) {
        if (logs[i].topics[0] == keccak256("TokenSwapped(address,uint256,uint256,address[])")) {
            uint256 amountIn = abi.decode(logs[i].data, (uint256));
            uint256 amountOut = abi.decode(logs[i].data[32:], (uint256));
            
            uint256 expectedOut = getExpectedOutput(amountIn);
            uint256 slippage = ((expectedOut - amountOut) * 10000) / expectedOut;
            
            assert(slippage <= 300); // 3% = 300 basis points
        }
    }
}
```

**Por qué es Crítico:**

Protege contra:
- Flash loan attacks
- Oracle manipulation
- Front-running excesivo

---

### 4.7 Invariante 6: No Modificación de Roles Durante Operación Activa

**Formulación Matemática:**

```
∀ t durante operación activa: 
  hasRole(ADMIN_ROLE, admin) == true
  hasRole(OPERATOR_ROLE, operator) == true
```

**Descripción:**

Los roles críticos no deben ser removidos durante operaciones activas del protocolo.

**Implementación para Testing:**

```solidity
function invariant_RolesIntegrity() public view {
    // Verificar que admin sigue teniendo el rol
    assertTrue(kipuBank.hasRole(kipuBank.ADMIN_ROLE(), adminAddress));
    
    // Verificar que hay al menos un OPERATOR
    // (implementación depende de tracking de roles)
}
```

**Por qué es Crítico:**

Evita que el protocolo quede sin administración y sea imposible de gestionar.

---

### 4.8 Invariante 7: Monotonía de Total Supply

**Formulación Matemática:**

```
∀ operación de depósito: totalUSDCBalance_después ≥ totalUSDCBalance_antes
∀ operación de retiro: totalUSDCBalance_después ≤ totalUSDCBalance_antes
```

**Descripción:**

Los depósitos siempre aumentan el total supply, los retiros siempre lo disminuyen. Nunca debe ocurrir lo contrario.

**Implementación para Testing:**

```solidity
function invariant_Monotonicity() public {
    uint256 balanceBefore = kipuBank.totalUSDCBalance();
    
    // Depositar
    kipuBank.depositETH{value: 1 ether}(0);
    uint256 balanceAfterDeposit = kipuBank.totalUSDCBalance();
    assert(balanceAfterDeposit > balanceBefore);
    
    // Retirar
    uint256 userBalance = kipuBank.getUSDCBalance(address(this));
    if (userBalance > 0) {
        kipuBank.withdrawUSDC(userBalance);
        uint256 balanceAfterWithdraw = kipuBank.totalUSDCBalance();
        assert(balanceAfterWithdraw < balanceAfterDeposit);
    }
}
```

---

## 5. Impacto de Violaciones de Invariantes

### 5.1 Tabla de Impactos

| Invariante | Severidad | Impacto Financiero | Impacto Operacional | Impacto Reputacional |
|-----------|-----------|-------------------|---------------------|---------------------|
| **Solvencia** | 🔴 CRÍTICO | Pérdida total de fondos usuarios | Colapso del protocolo | Destrucción de confianza |
| **Bank Cap** | 🟡 MEDIO | Exposición excesiva a riesgo | Posible illiquidez | Pérdida de confianza moderada |
| **Consistencia Balances** | 🔴 CRÍTICO | Doble gasto o fondos perdidos | Contabilidad corrupta | Pérdida de credibilidad |
| **Límites Diarios** | 🟡 MEDIO | Abuso del sistema | Riesgo regulatorio | Problemas legales |
| **Slippage** | 🟠 ALTO | Pérdidas por manipulación | Ataques económicos | Mala UX |
| **Roles Integrity** | 🔴 CRÍTICO | Sin gobierno | Protocolo inoperable | Abandono de usuarios |
| **Monotonía** | 🔴 CRÍTICO | Creación/destrucción errónea | Exploit de lógica | Colapso del sistema |

---

### 5.2 Análisis Detallado de Impactos

#### **Violación de Invariante de Solvencia**

**Escenario:**
```
totalUSDCBalance = 1,000,000 USDC (contabilidad interna)
Saldo real en contrato = 800,000 USDC
```

**Consecuencias Inmediatas:**
1. **Financiero:** Los primeros 800 usuarios pueden retirar, los últimos 200 pierden todo
2. **Bank Run:** Pánico masivo, todos intentan retirar simultáneamente
3. **Legal:** Demandas colectivas por pérdida de fondos
4. **Reputacional:** Marca destruida permanentemente

**Probabilidad de Recuperación:** ❌ **NULA**

**Medidas de Contención:**
- Pausa inmediata del protocolo
- Investigación forense de la causa
- Plan de compensación a usuarios afectados
- No hay forma de "arreglar" sin capital externo

---

#### **Violación de Invariante de Bank Cap**

**Escenario:**
```
globalBankCap = 1,000,000 USDC
totalUSDCBalance = 1,200,000 USDC (20% sobre límite)
```

**Consecuencias Inmediatas:**
1. **Riesgo de Liquidez:** Si todos retiran, podría no haber USDC suficiente en Uniswap para los swaps
2. **Exposición Excesiva:** Mayor superficie de ataque
3. **Pérdida de Control:** Violación de parámetros de riesgo establecidos

**Probabilidad de Recuperación:** ✅ **ALTA** (si se detecta temprano)

**Medidas de Contención:**
- Pausar depósitos
- Permitir solo retiros hasta bajar del cap
- Investigar cómo se violó el límite
- Implementar circuit breaker automático

---

#### **Violación de Consistencia de Balances**

**Escenario:**
```
totalUSDCBalance = 500,000 USDC
Σ(balances individuales) = 520,000 USDC
Diferencia = 20,000 USDC no contabilizados
```

**Consecuencias Inmediatas:**
1. **Doble Conteo:** Algunos usuarios tienen más crédito del que deberían
2. **Riesgo de Exploit:** Atacante podría retirar los 20k "fantasma"
3. **Auditoría Fallida:** Contabilidad no cuadra

**Probabilidad de Recuperación:** 🟡 **MEDIA**

**Medidas de Contención:**
- Pausa inmediata
- Snapshot de estado
- Análisis transacción por transacción
- Posible rollback si es reciente

---

#### **Violación de Slippage Protection**

**Escenario:**
```
Swap esperado: 1 ETH → 3,000 USDC
Swap real ejecutado: 1 ETH → 2,500 USDC
Slippage: 16.6% (excede el 3% permitido)
```

**Consecuencias Inmediatas:**
1. **Pérdida para Usuario:** $500 perdidos en un solo swap
2. **Vulnerabilidad Expuesta:** Atacantes pueden explotar sistemáticamente
3. **Mala UX:** Usuarios reciben menos de lo esperado

**Probabilidad de Recuperación:** ✅ **ALTA**

**Medidas de Contención:**
- Pausar swaps
- Revisar lógica de validación de slippage
- Compensar a usuarios afectados
- Deploy de fix urgente

---

## 6. Recomendaciones de Validación

### 6.1 Testing Automatizado de Invariantes

#### **Método 1: Foundry Invariant Testing**

```solidity
// test/invariants/InvariantTest.sol
contract InvariantTest is Test {
    KipuBankV3 kipuBank;
    Handler handler;
    
    function setUp() public {
        // Deploy contrato
        kipuBank = new KipuBankV3(...);
        
        // Handler ejecuta operaciones aleatorias
        handler = new Handler(kipuBank);
        
        // Definir target para fuzzing
        targetContract(address(handler));
    }
    
    // INVARIANTE 1: Solvencia
    function invariant_Solvency() public view {
        uint256 realBalance = IERC20(USDC).balanceOf(address(kipuBank));
        uint256 accountedBalance = kipuBank.totalUSDCBalance();
        
        assertGe(realBalance, accountedBalance, "Solvency violated");
    }
    
    // INVARIANTE 2: Bank Cap
    function invariant_BankCap() public view {
        assertLe(
            kipuBank.totalUSDCBalance(),
            kipuBank.globalBankCap(),
            "Bank cap exceeded"
        );
    }
    
    // INVARIANTE 3: Consistencia
    function invariant_BalanceConsistency() public view {
        uint256 totalGlobal = kipuBank.totalUSDCBalance();
        uint256 sumIndividual = handler.ghost_sumOfBalances();
        
        assertEq(totalGlobal, sumIndividual, "Balance inconsistency");
    }
}

// Handler que ejecuta operaciones aleatorias
contract Handler is Test {
    KipuBankV3 kipuBank;
    uint256 public ghost_sumOfBalances;
    address[] public users;
    
    constructor(KipuBankV3 _bank) {
        kipuBank = _bank;
        
        // Crear usuarios de prueba
        for (uint i = 0; i < 10; i++) {
            users.push(address(uint160(i + 1)));
        }
    }
    
    function depositETH(uint256 amount, uint256 userSeed) public {
        amount = bound(amount, 0.01 ether, 10 ether);
        address user = users[userSeed % users.length];
        
        vm.deal(user, amount);
        vm.prank(user);
        
        try kipuBank.depositETH{value: amount}(0) {
            ghost_sumOfBalances += kipuBank.getUSDCBalance(user);
        } catch {}
    }
    
    function withdrawUSDC(uint256 amount, uint256 userSeed) public {
        address user = users[userSeed % users.length];
        uint256 balance = kipuBank.getUSDCBalance(user);
        
        if (balance == 0) return;
        
        amount = bound(amount, 1, balance);
        
        vm.prank(user);
        try kipuBank.withdrawUSDC(amount) {
            ghost_sumOfBalances -= amount;
        } catch {}
    }
}
```

**Ejecutar:**
```bash
forge test --match-path test/invariants/* -vvv
```

---

#### **Método 2: Echidna Property Testing**

```yaml
# echidna.yaml
testMode: assertion
testLimit: 10000
timeout: 3600
coverage: true
deployer: "0x41414141"
sender: ["0x42424242", "0x43434343"]
```

```solidity
// test/echidna/EchidnaTest.sol
contract EchidnaTest {
    KipuBankV3 kipuBank;
    
    constructor() {
        kipuBank = new KipuBankV3(...);
    }
    
    function echidna_solvency() public view returns (bool) {
        uint256 realBalance = IERC20(USDC).balanceOf(address(kipuBank));
        uint256 accountedBalance = kipuBank.totalUSDCBalance();
        return realBalance >= accountedBalance;
    }
    
    function echidna_bankCap() public view returns (bool) {
        return kipuBank.totalUSDCBalance() <= kipuBank.globalBankCap();
    }
}
```

**Ejecutar:**
```bash
echidna . --contract EchidnaTest --config echidna.yaml
```

---

### 6.2 Monitoring en Producción

#### **Dashboard de Monitoreo en Tiempo Real**

```javascript
// scripts/monitor.js
const ethers = require('ethers');

async function monitorInvariants() {
    const provider = new ethers.providers.JsonRpcProvider(RPC_URL);
    const kipuBank = new ethers.Contract(ADDRESS, ABI, provider);
    
    setInterval(async () => {
        // INVARIANTE 1: Solvencia
        const realBalance = await usdc.balanceOf(kipuBank.address);
        const accountedBalance = await kipuBank.totalUSDCBalance();
        
        if (realBalance.lt(accountedBalance)) {
            alert("🚨 CRITICAL: Solvency violated!");
            pauseProtocol();
        }
        
        // INVARIANTE 2: Bank Cap
        const bankCap = await kipuBank.globalBankCap();
        if (accountedBalance.gt(bankCap)) {
            alert("⚠️  WARNING: Bank cap exceeded!");
        }
        
        // INVARIANTE 3: Slippage extremo
        const lastSwap = await getLastSwapEvent();
        if (lastSwap.slippage > 5) { // 5%
            alert("⚠️  WARNING: High slippage detected!");
        }
        
        console.log(`✅ All invariants holding - ${new Date()}`);
    }, 60000); // Check cada minuto
}
```

---

#### **Circuit Breaker Automático On-Chain**

```solidity
// Agregar al contrato
uint256 public lastInvariantCheck;
uint256 public constant CHECK_FREQUENCY = 1 hours;

modifier checkInvariants() {
    _;
    
    if (block.timestamp > lastInvariantCheck + CHECK_FREQUENCY) {
        _validateInvariants();
        lastInvariantCheck = block.timestamp;
    }
}

function _validateInvariants() internal {
    // Check solvency
    uint256 realBalance = IERC20(USDC).balanceOf(address(this));
    uint256 accountedBalance = totalUSDCBalance;
    
    if (realBalance < accountedBalance) {
        _pause();
        emit InvariantViolated("Solvency", block.timestamp);
    }
    
    // Check bank cap
    if (accountedBalance > globalBankCap) {
        _pause();
        emit InvariantViolated("BankCap", block.timestamp);
    }
}

// Aplicar a funciones críticas
function depositETH(uint256 minUSDCout) 
    external 
    payable 
    checkInvariants  // ← Auto-check después de operación
{
    // ...
}
```

---

### 6.3 Auditoría Manual y Code Review

#### **Checklist de Revisión:**

**Invariante de Solvencia:**
- [ ] Verificar que todos los transfers externos usen `safeTransfer`
- [ ] Confirmar que `totalUSDCBalance` se actualiza ANTES de transfers
- [ ] Buscar paths donde `totalUSDCBalance` pueda incrementarse sin transferencia real
- [ ] Validar que no hay functions que modifiquen balance sin contabilizar

**Invariante de Bank Cap:**
- [ ] Revisar todos los puntos donde se incrementa `totalUSDCBalance`
- [ ] Confirmar que TODOS tienen check de `<= globalBankCap`
- [ ] Buscar race conditions en deposits concurrentes
- [ ] Validar que `setGlobalBankCap` no permite valores menores al balance actual

**Invariante de Consistencia:**
- [ ] Trace manual de todas las operaciones que modifican balances
- [ ] Confirmar que incrementos en `usdcBalances[user]` == incrementos en `totalUSDCBalance`
- [ ] Buscar underflows/overflows en operaciones de balance
- [ ] Validar que no hay doble conteo en ningún flujo

---

### 6.4 Formal Verification

#### **Usando Certora Prover**

```solidity
// certora/specs/KipuBank.spec
methods {
    function totalUSDCBalance() external returns (uint256) envfree;
    function getUSDCBalance(address) external returns (uint256) envfree;
    function globalBankCap() external returns (uint256) envfree;
}

// INVARIANTE: Solvency
invariant solvency()
    to_mathint(USDC.balanceOf(currentContract)) >= to_mathint(totalUSDCBalance())

// INVARIANTE: Bank Cap
invariant bankCap()
    totalUSDCBalance() <= globalBankCap()

// RULE: Deposit aumenta balance
rule depositIncreasesBalance(address user, uint256 amount) {
    env e;
    uint256 balanceBefore = getUSDCBalance(user);
    
    depositETH(e, amount);
    
    uint256 balanceAfter = getUSDCBalance(user);
    assert balanceAfter >= balanceBefore;
}
```

**Ejecutar:**
```bash
certoraRun certora/specs/KipuBank.spec --verify KipuBankV3:certora/specs/KipuBank.spec
```

---

## 7. Conclusión y Próximos Pasos

### 7.1 Estado Actual del Protocolo

**Nivel de Madurez: 65/100** 🟡

| Categoría | Puntuación | Status |
|-----------|-----------|--------|
| Cobertura de Tests | 60% | 🟡 Insuficiente |
| Documentación | 75% | ✅ Aceptable |
| Seguridad de Código | 70% | 🟡 Mejorable |
| Control de Acceso | 50% | 🔴 Crítico |
| Validación de Invariantes | 40% | 🔴 Ausente |
| Monitoreo | 0% | 🔴 No implementado |

**Veredicto:** El protocolo **NO está listo para mainnet** en su estado actual.

---

### 7.2 Roadmap para Alcanzar Madurez de Producción

#### **FASE 1: Correcciones Críticas (2-3 semanas)**

**Prioridad MÁXIMA:**

1. **Implementar Multi-Sig para ADMIN_ROLE**
   - Gnosis Safe con 3/5 firmas
   - Timelock de 48h para operaciones críticas
   - Estimado: 3 días

2. **Limitar `emergencyWithdraw()`**
   - Máximo 10% del total por día
   - Requiere propuesta + timelock
   - Estimado: 2 días

3. **Whitelist Obligatoria para Tokens**
   - Solo tokens verificados manualmente
   - Proceso de auditoría previo
   - Estimado: 1 día

4. **Usar `block.number` en lugar de `block.timestamp`**
   - Para límites diarios
   - Prevenir manipulación de tiempo
   - Estimado: 1 día

5. **Validación Cruzada Chainlink + Uniswap**
   - Detectar manipulación de precios
   - Máximo 5% de desviación permitida
   - Estimado: 3 días

6. **Reducir `PRICE_STALE_THRESHOLD` a 1 hora**
   - De 12h a 1h
   - Configuración más segura
   - Estimado: 0.5 días

---

#### **FASE 2: Testing Comprehensivo (2-3 semanas)**

1. **Aumentar Cobertura a 95%+**
   - Tests faltantes identificados en Sección 2.1
   - Estimado: 5 días

2. **Implementar Invariant Testing**
   - Foundry invariants (Sección 6.1)
   - Echidna property testing
   - Estimado: 4 días

3. **Fuzzing Agresivo**
   - 100,000+ runs
   - Todas las funciones públicas
   - Estimado: 2 días

4. **Integration Tests con Forks**
   - Mainnet fork testing
   - Escenarios de alta congestión
   - Estimado: 3 días

5. **Stress Testing**
   - 1000+ usuarios simultáneos
   - Gas optimization bajo carga
   - Estimado: 2 días

---

#### **FASE 3: Auditoría Externa (4-6 semanas)**

1. **Auditoría de Firma Reconocida**
   - Trail of Bits / OpenZeppelin / Consensys Diligence
   - Costo: $50k - $100k USD
   - Duración: 3-4 semanas

2. **Implementar Correcciones de Auditoría**
   - Resolver todos los findings HIGH/CRITICAL
   - Re-audit si cambios mayores
   - Duración: 1-2 semanas

3. **Auditoría Económica**
   - Verificar incentivos y game theory
   - Simular ataques económicos
   - Duración: 1 semana

---

#### **FASE 4: Infraestructura de Monitoreo (1-2 semanas)**

1. **Dashboard de Monitoreo**
   - Dune Analytics o Tenderly
   - Alerts en tiempo real
   - Estimado: 4 días

2. **Circuit Breakers On-Chain**
   - Auto-pausa ante anomalías
   - Como se especificó en Sección 6.2
   - Estimado: 3 días

3. **Incident Response Runbook**
   - Procedimientos de emergencia documentados
   - Equipo 24/7 de respuesta
   - Estimado: 2 días

---

#### **FASE 5: Despliegue Gradual (4-8 semanas)**

1. **Testnet Final (Sepolia)**
   - Bug bounty program ($10k-$50k)
   - 2 semanas de testing público
   - Community audit

2. **Mainnet Launch con Límites Bajos**
   - Bank Cap inicial: $100k
   - Límites por usuario: $1k/día
   - Duración: 2 semanas

3. **Incremento Gradual de Límites**
   - Si no hay incidents, aumentar cada semana:
     - Semana 1: $100k cap
     - Semana 2: $500k cap
     - Semana 3: $1M cap
     - Semana 4+: Según demanda

4. **Programa de Bug Bounty Permanente**
   - Immunefi platform
   - Rewards hasta $100k por CRITICAL
   - Mantener indefinidamente

---

### 7.3 Acciones Inmediatas Requeridas

**Antes de cualquier despliegue en mainnet:**

- [ ] **Implementar multi-sig** (NO NEGOCIABLE)
- [ ] **Limitar emergencyWithdraw()** (NO NEGOCIABLE)
- [ ] **Whitelist de tokens** (NO NEGOCIABLE)
- [ ] **Auditoría externa completa** (NO NEGOCIABLE)
- [ ] **Invariant testing** con Foundry/Echidna
- [ ] **Validación cruzada de precios** Chainlink + Uniswap
- [ ] **Circuit breakers** automáticos
- [ ] **Monitoreo 24/7** implementado
- [ ] **Bug bounty** program activo
- [ ] **Runbook de incidentes** documentado

---

### 7.4 Costos Estimados para Madurez Completa

| Item | Costo | Tiempo |
|------|-------|--------|
| Desarrollo de correcciones | $15k | 4 semanas |
| Testing comprehensivo | $8k | 2 semanas |
| Auditoría externa | $75k | 4-6 semanas |
| Infraestructura monitoreo | $5k | 2 semanas |
| Bug bounty program | $20k | Ongoing |
| **TOTAL ESTIMADO** | **$123k** | **12-14 semanas** |

---

### 7.5 Consideraciones Finales

#### **¿Vale la pena continuar?**

**SÍ, si:**
- ✅ Hay presupuesto para auditoría profesional
- ✅ Hay equipo dedicado a mantenimiento 24/7
- ✅ Se puede implementar multi-sig y descentralizar control
- ✅ Hay plan de respuesta a incidentes

**NO, si:**
- ❌ No hay presupuesto para auditoría ($75k+)
- ❌ ADMIN será una cuenta EOA sin multi-sig
- ❌ No hay equipo de monitoreo continuo
- ❌ Se planea lanzar "y olvidar"

---

### 7.6 Mensaje Final

El protocolo **KipuBankV3** demuestra competencia técnica sólida y comprensión de integración DeFi. Sin embargo, como análisis de amenazas revela, **tiene múltiples vulnerabilidades críticas** que deben ser resueltas antes de mainnet.

**La diferencia entre un proyecto exitoso y un hack de $1M+ está en ejecutar estos próximos pasos con disciplina.**

Los invariantes identificados, vectores de ataque documentados y recomendaciones proporcionadas conforman un roadmap claro hacia la madurez. Seguir este camino requiere:

1. **Humildad:** Reconocer que el código inicial siempre tiene bugs
2. **Paciencia:** No rushear a producción sin auditoría
3. **Recursos:** Invertir en seguridad antes del launch
4. **Disciplina:** Implementar TODOS los checks, no solo "los más importantes"

**Web3 no perdona la mediocridad en seguridad.** Este análisis de amenazas es el primer paso para garantizar que KipuBankV3 sea un protocolo que los usuarios puedan confiar con sus fondos.

---

### 7.7 Referencias y Recursos

**Auditorías Recomendadas:**
- Trail of Bits: https://www.trailofbits.com/
- OpenZeppelin: https://openzeppelin.com/security-audits
- Consensys Diligence: https://consensys.io/diligence

**Herramientas de Testing:**
- Foundry: https://book.getfoundry.sh/
