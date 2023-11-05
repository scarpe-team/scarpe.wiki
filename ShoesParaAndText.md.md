How does Shoes handle the .text field? And replace? What about TextDrawable (called TextBlock in Shoes3) subclasses for em(), strong(), etc?

Lets start with an example program, run in Shoes3:

```
Shoes.app do
  @p = para "Yo"
  @p2 = para em("Yo")
  @p3 = para "Yo from", strong("Shoes")
  @p4 = para [@p, @p2, @p3].map { |p| p.text.inspect }.join(" / ")
  button "OK" do
    @p.replace "Clicked"
  end
end
```

And here's a screenshot of it:

<img width="614" alt="Screenshot 2023-11-05 at 16 45 43" src="https://github.com/scarpe-team/scarpe/assets/82408/ddf164f4-d49a-4ae1-bca7-51fde2b9bde5">

What does this tell us? Several things.

First off, calling .text() is gonna give us just the strings -- any em(), strong() etc seems to get dropped. We can pass a list of params and it works fine. Also an array like "para(['ArrayYo'])" it turns out, though we didn't show that here. But actually Shoes seems to call flatten or similar, so array-of-array is also fine.

So text isn't like a normal property or style -- it needs to keep track of structure for em/strong/etc, but doesn't show that when called.

You can stack em/strong/etc more or less how you please:

```
Shoes.app do
  @p = para "PlainYo"
  @p2 = para em(strong("EmphaStrongYo"))
  @p3 = para em(strong("EmphaStrong "), " EmphaYo "), ", Yo"
  para "P3 text: #{@p3.text.inspect}"
end
```

And it works - appropriate stacking of string vs em:

<img width="609" alt="Screenshot 2023-11-05 at 17 15 18" src="https://github.com/scarpe-team/scarpe/assets/82408/c02b72b0-0e2a-4834-9bcc-0a5318cb0558">
