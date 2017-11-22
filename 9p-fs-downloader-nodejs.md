    const fs = require('fs')
    var http = require('http')

    var download = function(url, dest, cb) {
        var file = fs.createWriteStream(dest)
        var request = http.get(url, function(response) {
            response.pipe(file)
            file.on('finish', function() {
                file.close(cb)
            })
        })
    }

    var file = JSON.parse(fs.readFileSync("./fs.json"))



    var files = []
    function recurse(children, cd) {
        for (var i = 0; i < children.length; i ++) {
            files.push({ name: cd + "/" + children[i].name, mode: children[i].mode})

            if (typeof children[i].c != "undefined") {
                files.push({ name: cd + "/" + children[i].name + ".bz2", mode: "1"} )
            }
            if (typeof children[i].src != "undefined") {
                files.push({ name: "/" + children[i].src, mode: "1"} )
            }
            if (typeof children[i].c != "undefined" && typeof children[i].src != "undefined") {
                files.push({ name: "/" + children[i].src + ".bz2", mode: "1"} )
            }
            //files
            if (typeof children[i].child == "object") {
                recurse(children[i].child, cd + "/" + children[i].name)
            }
        //    recurse(children[i].child)
        }
    }
    recurse(file.fs, "")


    console.log(files)

    var cnt = 0
    var block = false
    var interval = setInterval(function() {
        if (block) {
            return
        }
        if (cnt == files.length) {
            clearInterval(interval)
            console.log("Finished!")
            return
        }

        var file = "./fs" + files[cnt].name
        block = true

        console.log("(" + (cnt + 1) + "/" + files.length + ") " + file)

        if (fs.existsSync(file)) {
            console.log("allready exists "+file)
            cnt ++
            block = false
        } else {
            if (files[cnt].mode.charAt(0) == "4") {
                console.log("Made dir " + file)
                fs.mkdirSync(file)
                cnt ++
                block = false
            } else {
                download("http://s-macke.github.io/jor1k/openrisc-sys/fs" + files[cnt].name, file, function(f) {
                    console.log("downloaded "+file)
                    cnt ++
                    block = false
                })
            }
        }
    }, 0)
