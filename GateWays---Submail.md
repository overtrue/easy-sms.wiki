https://www.mysubmail.com/chs/documents/developer/index

## Usage

```php

$config = [
    'gateways' => [
        'submail' => [
            'app_id' => '12345',
            'app_key' => 'xxxxxxxxxxxx',
            'project' => 'F2w0X2'
        ],
    ],
];

$easySms = new EasySms($config);

$response = $easySms->gateway('submail')->send(12888888888, '', [
        'code' => '147258',
        'time' => '5'
    ]);
```