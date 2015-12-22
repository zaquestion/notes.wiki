On appending arrays
--

```
zaq:~$ php -a
Interactive mode enabled

php > $w = 1;
php > $as = [2, 3, 4];
php > $l = [$w] + $as;
php > print_r($l);
Array
(
    [0] => 1
    [1] => 3
    [2] => 4
)
```

Because the plus operator in php treats number indexs like keys so it behaves like array_merge with keys
```
php > $w2 = [];
php > print_r($w2);
Array
(
)
php > $w2[1] = 0;
php > print_r($w2);
Array
(
    [1] => 0
)
php > $l3 = $w2 + $as;
php > print_r($l3);
Array
(
    [1] => 0
    [0] => 2
    [2] => 4
)
```

For ref: http://php.net/manual/en/function.array-merge.php

Note: array_merge can tell the difference so that works fine
```
php > $l2 = array_merge([$w], $as);
php > print_r($l2);
Array
(
    [0] => 1
    [1] => 2
    [2] => 3
    [3] => 4
)
```