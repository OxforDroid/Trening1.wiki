<!-- HTML generated using hilite.me --><div style="background: #ffffff; overflow:auto;width:auto;border:solid gray;border-width:.1em .1em .1em .8em;padding:.2em .6em;"><table><tr><td><pre style="margin: 0; line-height: 125%">1
2
3
4
5
6</pre></td><td><pre style="margin: 0; line-height: 125%"> mEditText <span style="color: #333333">=</span> <span style="color: #333333">(</span>EditText<span style="color: #333333">)</span>findViewById<span style="color: #333333">(</span>R<span style="color: #333333">.</span><span style="color: #0000CC">id</span><span style="color: #333333">.</span><span style="color: #0000CC">editText</span><span style="color: #333333">);</span>
                String massagetext <span style="color: #333333">=</span> mEditText<span style="color: #333333">.</span><span style="color: #0000CC">getText</span><span style="color: #333333">().</span><span style="color: #0000CC">toString</span><span style="color: #333333">();</span>
                Intent intent <span style="color: #333333">=</span> <span style="color: #008800; font-weight: bold">new</span> Intent<span style="color: #333333">(</span><span style="color: #008800; font-weight: bold">this</span><span style="color: #333333">,</span>Resiver<span style="color: #333333">.</span><span style="color: #0000CC">class</span><span style="color: #333333">);</span>
                intent<span style="color: #333333">.</span><span style="color: #0000CC">putExtra</span><span style="color: #333333">(</span>Resiver<span style="color: #333333">.</span><span style="color: #0000CC">EXTRA_MESSAGE</span><span style="color: #333333">,</span>massagetext<span style="color: #333333">);</span>
                startActivity<span style="color: #333333">(</span>intent<span style="color: #333333">);</span>
                <span style="color: #008800; font-weight: bold">break</span><span style="color: #333333">;</span>
</pre></td></tr></table></div>

***
1. ghgf1. 
1. ry
1. ghjjk
1. gjh