> link de referência da documentação juno: [Juno dev docs](https://dev.juno.com.br/api/v2#operation/createCharge)

# CreateCharge
```php
include '../vendor/autoload.php';

use Webgopher\Juno\Api\Charges\ChargesCreate;
use Webgopher\Juno\Core\Environment\SandboxEnvironment;
use Webgopher\Juno\Core\Http\JunoClient;

$clientId = '...';
$clientSecret = '...';
$secretToken = '...';

$environment = new SandboxEnvironment($clientId, $clientSecret, $secretToken);

$juno = new JunoClient($environment);

echo '<pre>';

//Ref: https://dev.juno.com.br/api/v2#operation/createCharge

$data = [
    'charge' => [
        'description' => 'teste',
        'amount' => 1000.0,
        'paymentTypes' => ['CREDIT_CARD'], 
    ],
    'billing' => [
        'name' => 'teste',
        'document' => 'cpf/cnpj',
        'email' => 'email@email.com',
        'address' => [
            'street' => 'Rua',
            'number' => '123',
            'complement' => 'ap 234',
            'neighborhood' => 'Bairro',
            'city' => 'Cidade',
            'state' => 'UF',
            'postCode' => '99999999',
        ]
    ]
];

$response = $juno->execute(new ChargesCreate($data));

//Para tratar erros da api, tais como Cartão inválido, Endereço inválido, etc.
if (!isset($response->status_code) || (!in_array(@$response->status_code, [200, 204]) && isset($response['body']))) {
    return [
        'status_code' => json_decode($response['body'])->status,
        'errorCode' => json_decode($response['body'])->details[0]->errorCode,
        'reason_phrase' => json_decode($response['body'])->details[0]->message
    ];
}

var_dump($response);
```