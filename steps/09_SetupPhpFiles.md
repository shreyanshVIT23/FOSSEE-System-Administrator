# PHP OIDC App - Full File Contents

This document includes full PHP code for your OIDC app. The content has been generalized for reusability across different setups. Replace placeholders like `YOUR_KEYCLOAK_DOMAIN`, `YOUR_REALM`, `YOUR_CLIENT_ID`, and `YOUR_CLIENT_SECRET` with actual values.

---

## 1. `session.php`

```php
<?php
// Enforce strong cookie and session settings
session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'domain' => 'YOUR_APP_DOMAIN',
    'secure' => true,
    'httponly' => true,
    'samesite' => 'Lax'
]);

ini_set('session.use_strict_mode', 1);
ini_set('session.use_only_cookies', 1);
ini_set('session.cookie_httponly', 1);
ini_set('session.cookie_secure', 1);
ini_set('session.cookie_samesite', 'Lax');

session_start();
```

---

## 2. `oidc-client.php`

```php
<?php
require 'vendor/autoload.php';

use Jumbojett\OpenIDConnectClient;

function getOIDCClient(): OpenIDConnectClient {
    $oidc = new OpenIDConnectClient(
        'https://YOUR_KEYCLOAK_DOMAIN/realms/YOUR_REALM',
        'YOUR_CLIENT_ID',
        'YOUR_CLIENT_SECRET'
    );

    $oidc->setVerifyHost(true);
    $oidc->setVerifyPeer(true);
    $oidc->setRedirectURL('https://YOUR_APP_DOMAIN/callback.php');
    $oidc->addScope(['openid', 'profile', 'email']);

    return $oidc;
}
```

---

## 3. `index.php`

```php
<?php
require 'session.php';
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>PHP OIDC App</title>
    <link href="/public/css/tailwind.css" rel="stylesheet">
</head>
<body class="bg-gray-100 min-h-screen flex items-center justify-center">
    <div class="bg-white shadow-lg rounded-lg p-8 max-w-md w-full text-center">
        <h1 class="text-2xl font-bold text-gray-800 mb-6">Welcome to the PHP Application</h1>

        <?php if (isset($_SESSION['user_info'])): ?>
            <?php $userInfo = $_SESSION['user_info']; ?>
            <h2 class="text-xl font-semibold text-blue-600 mb-2">
                Hello, <?= htmlspecialchars($userInfo->name ?? 'User', ENT_QUOTES, 'UTF-8'); ?>
            </h2>
            <p class="text-gray-600 mb-6">
                Email: <?= htmlspecialchars($userInfo->email ?? '', ENT_QUOTES, 'UTF-8'); ?>
            </p>
            <a href="logout.php" class="inline-block bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600 transition">
                Logout
            </a>
        <?php else: ?>
            <p class="text-gray-600 mb-6">You are not logged in.</p>
            <a href="login.php" class="inline-block bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600 transition">
                Login with Keycloak
            </a>
        <?php endif; ?>
    </div>
</body>
</html>
```

---

## 4. `login.php`

```php
<?php
require 'session.php';
require 'oidc-client.php';

try {
    $oidc = getOIDCClient();
    $oidc->authenticate(); // Redirects to Keycloak
} catch (Exception $e) {
    error_log("OIDC login error: " . $e->getMessage());
    header("Location: /error.php");
    exit();
}
```

---

## 5. `callback.php`

```php
<?php
require 'session.php';
require 'oidc-client.php';

try {
    $oidc = getOIDCClient();

    // Exchange code for tokens
    $oidc->authenticate();

    // Save user info + tokens securely
    $_SESSION['user_info'] = $oidc->requestUserInfo();
    $_SESSION['id_token'] = $oidc->getIdToken();
    $_SESSION['access_token'] = $oidc->getAccessToken();
    $_SESSION['refresh_token'] = $oidc->getRefreshToken();

    // Regenerate session ID to prevent fixation
    session_regenerate_id(true);

    header("Location: /index.php");
    exit();
} catch (Exception $e) {
    error_log("OIDC callback error: " . $e->getMessage());
    header("Location: /error.php");
    exit();
}
```

---

## 6. `logout.php`

```php
<?php
require 'session.php';
require 'oidc-client.php';

$id_token = $_SESSION['id_token'] ?? null;

// Destroy only local PHP session
session_unset();
session_destroy();

// Redirect to Keycloak for global logout
if ($id_token) {
    $oidc = getOIDCClient();
    $logout_url = $oidc->getProviderConfigValue("end_session_endpoint");
    $logout_url .= '?id_token_hint=' . urlencode($id_token) . '&post_logout_redirect_uri=' . urlencode('https://YOUR_APP_DOMAIN/index.php');
    header('Location: ' . $logout_url);
    exit();
}

// Fallback redirect
header("Location: /index.php");
exit();
```

---

## 7. `error.php`

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Error - PHP OIDC App</title>
    <link href="/public/css/tailwind.css" rel="stylesheet">
</head>
<body class="bg-red-50 min-h-screen flex items-center justify-center">
    <div class="bg-white shadow-lg rounded-lg p-8 max-w-md w-full text-center border border-red-300">
        <h1 class="text-2xl font-bold text-red-600 mb-4">Something went wrong</h1>
        <p class="text-gray-700 mb-6">Authentication failed or an unexpected error occurred.</p>
        <a href="/index.php" class="inline-block bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600 transition">
            Return Home
        </a>
    </div>
</body>
</html>
```

---

> **Instructions:**
>
> 1. Replace placeholders with your actual domain and Keycloak client details.
> 2. Place compiled Tailwind CSS in `/public/css/tailwind.css`.
> 3. Ensure PHP, Composer dependencies, and HTTPS setup are configured properly.
> 4. Review and test session, login, callback, and logout flows.
