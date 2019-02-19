Welcome to the oxygen-responsive-menu wiki!

Below are some FAQ:

## How to remove the word "Menu"?

In the plugin's php file, change

```
'mainMenu' => sprintf( '<span class="hamburger-box"><span class="hamburger-inner"></span></span><span class="hamburger-label">%s</span>', __( 'Menu', 'genesis-sample' ) ),
```

to

```
'mainMenu' => sprintf( '<span class="hamburger-box"><span class="hamburger-inner"></span></span><span class="hamburger-label"></span>' ),
```

## How to increase the hamburger menu size?

In the plugin's css file, add

```
.hamburger {
  transform: scale(1.5);
}
```