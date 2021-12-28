auth 인증 관련

```
// config\auth.php
'guards' => [
  'web' => [
    'driver' => 'passport',
    'provider' => 'users',
  ],
]
```

```
// routes\web.php
Route::middleware(['auth:web', 'scopes:user-web-passport'])->group(function () {
  // ....
}
```

```
// Test.php
Artisan::call('passport:client', [
  '--password' => true,
  '--name' => 'user-web-passport',
  '--provider' => 'users', // 추가
]);

Passport::actingAs(
  $loginUser,
  'user-web-passport',
  'web' // 추가
);
```