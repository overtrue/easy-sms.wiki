https://luosimao.com/docs/api/

## Usage

```php
$config = [
    'gateways' => [
        'luosimao' => [
            'app_key' => 'xxxxxxxxxxxx',
        ],
    ],
];

$easySms = new EasySms($config);

$response = $easySms->gateway('luosimao')->send(19188888888, '测试信息【测试】');
```