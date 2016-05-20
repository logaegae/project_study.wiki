```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Document</title>
    </head>

    <body>
        <table border="1" width="100%">
            <thead> <!--헤드라인, 두꺼워지면서 가운데로 감, 웹표준 스타일-->
                <tr> <!--tr은 행, td는 열, tr 다음에 td)-->
                    <th>head</th> <!--head는 th에 주의-->
                    <th>head</th>
                    <th>head</th>
                    <th>head</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td>body</td>
                    <td>body</td>
                    <td>body</td>
                    <td>body</td>
                </tr>
            </tbody>

            <tfoot> <!-- 어느위치에 써도 항상 표 밑, 프로그램(리딩기 등)이 마지막이라고 인식-->
                <tr>
                    <td>foot</td>
                    <td>foot</td>
                    <td>foot</td>
                    <td>foot</td>
                </tr>
            </tfoot>
            <tbody>
                <tr>
                    <td>body</td>
                    <td>body</td>
                    <td>body</td>
                    <td>body</td>
                </tr>
            </tbody>
        </table>
    </body>
</html>
```