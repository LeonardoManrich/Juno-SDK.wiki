```php 
$body = [
    'chargeId' => 'chr_D2AB8416272B8586C9D73F906C387A29',
    'billing' => [
        'email' => 'teste@mail.com.br',
        'address' => [
            'street' => 'Rua natal',
            'number' => '2340',
            'complement' => 'sala 01',
            'neighborhood' => 'Tropical',
            'city' => 'Cascavel',
            'state' => 'PR',
            'postCode' => '85807100',
        ],
        'delayed' => true,
    ],
    'creditCardDetails' => [
        'creditCardHash' => '9ec44a7b-b742-4900-be62-2f49d0f50ed2'
    ]
];
        
var_dump(CreatePayment::createPayment($body));
```