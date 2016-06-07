# All IE version  - IE           

```
ex>
<!–[if IE]>
<link rel=”stylesheet” type=”text/css” href=”common.IE.css” />
<![endif]–>
```
# Selection of version x - IE x
```
ex>
<!—[if IE 8.0]>
<meta http-equiv=”X-UA-Compatible” content=”IE=edge” />
<![endif]–>
```
# Selection of version excluded version x - !IE x

<!—[if !IE 8]>
<script type=”text/javascript” src=”compatible.IE.js”></script>
<![endif]–>

# Selection of larger version number than X - gt IE x
```
ex>
<!—[if gt IE 7]>
<link rel=”stylesheet” type=”text/css” href=”common.IE.css” />
<![endif]–>
```

# Selection of smaller version number than X - lt IE x
```
ex>
<!—[if lt IE 7]>
<meta http-equiv=”imagetoolbar” content=”no” />
<![endif]–>
```

# Selection of larger or equal version number than x - gte IE x
```
ex>
<!—[if gte IE 7]>
<link rel=”stylesheet” type=”text/css” href=”common.IE.css” />
<![endif]–>
```
# Selection of smaller or equal version number than x - lte IE x
```
ex>
<!—[if lte IE 7]>
<meta http-equiv=”imagetoolbar” content=”no” />
<![endif]–>
```
