1. base64 encode
```
// java
String data = "{\"key1\" : \"value123\",\"key2\" : \"value456\"}";
Base64.encode(data.getBytes())

// php
$data = [
    'key1' => 'value123',
    'key2' => 'value456',
];
vase64_encode(json_encode($data));
```

2. 한글 처리시(euc-kr 인코딩 요구시)
```
// java
String data = "{\"키1\" : \"값123\",\"키2\" : \"값456\"}";
Base64.encode(data.getBytes())

// php
$data = [
    '키1' => '값123',
    '키2' => '값456',
];
base64_encode(mb_convert_encoding(json_encode($data, JSON_UNESCAPED_UNICODE), 'euc-kr', 'utf-8'));
```
