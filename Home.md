
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recursive</title>
</head>

<body>
    <h1>Recursive</h1>
</body>
<script>
    var root = {
        name: 'root1',
        id: 1,
        parent: 0,
        children: [
            {
                name: 'root2',
                id: 2,
                parentId: 1,
                children: [
                    {
                        name: 'root3',
                        id: 3,
                        parentId: 2,
                        children: [
                            {
                                name: 'root11',
                                id: 11,
                                parentId: 3,
                                children: []
                            }
                        ]
                    },
                    {
                        name: 'root4',
                        id: 4,
                        parentId: 2,
                        children: []
                    }
                ]
            },
            {
                name: 'root5',
                id: 5,
                parentId: 1,
                children: [
                    {
                        name: 'root6',
                        id: 6,
                        parentId: 5,
                        children: []
                    },
                    {
                        name: 'root7',
                        id: 7,
                        parentId: 5,
                        children: []
                    },
                    {
                        name: 'root8',
                        id: 8,
                        parentId: 5,
                        children: [
                            {
                                name: 'root9',
                                id: 9,
                                parentId: 8,
                                children: []
                            },
                            {
                                name: 'root10',
                                id: 10,
                                parentId: 8,
                                children: []
                            }
                        ]
                    }
                ]
            }
        ]

    }


    document.write(`${root.name} <br />`);

    function recursive(children) {
        document.write("<ul>")
        for (var a = 0; a < children.length; a++) {
            document.write("<li>" + children[a].name + "</li>");
            recursive(children[a].children)
        }
        document.write("</ul>")
    }
    recursive(root.children)

</script>

</html>
