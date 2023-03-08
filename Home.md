**Quark** is a ultra-fast and clear PHP framework built on the theory of interfaces!

********
# Structure
![image](https://user-images.githubusercontent.com/77342137/206212183-95fbe4ec-57a2-476c-bde9-9c64079b0e71.png)


# A simple example:

##Template

`<title>**{$title}**</title>`
`<p>**{$$copyright}**</p>`
`**{if $logo}**`
	`<img src="**{$logo}**" alt="logo" />`
`**{end}**`

`**{foreach $slider['main']['list'] as $value} **`
	`<li class="slider">`
		`<a href="**{$value['link']}**">`
			`<img src="**{$value['image']}**" alt="**{$value['info']}**" />`
		`</a>`
	`</li> `
`**{end}**`


##ORM
$orm->where(['id'=>1])->select();
$orm->where('id = ?', 1)->select();


##Routing
`[alias]`
 `= index`

`[route]`
`admin/* = admin/autoinclude.php`
`* => controllers/`


