css variables
:root{
    /*define variables*/
    --heading-color:value
    --button-color:value
}
/*usage*/
h1{
    color:var(--heading-color)
}

/*responsive text*/
clamp function-(minsize,,maxsize)
usage-(font-size:clamp(min,10vw,max))

/*image responsive*/
ex:
img{
    width:100%;
    max-width:500px;
}
-------------------------------------------------------------------------------
=====
Grid
=====
grid lines
grid cell
grid track-space bw 2 adjacent lines
grid area -space bw any 4 grid lines