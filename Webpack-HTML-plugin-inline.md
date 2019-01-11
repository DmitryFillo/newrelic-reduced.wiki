Do this:

```
  new HtmlWebpackPlugin({
    ...,
    inlineNRReduced: fs.readFileSync('./node_modules/newrelic-reduced/lib/index.js', 'utf8'),
  }),
```

And then in the template:

```
  <!-- NR -->
  <script type="text/javascript">
    window.NRReducedID = "#{nrCreds.id}";
    window.NRReducedKey = "#{nrCreds.key}";
    window.NRReducedFactor = "#{nrCreds.factor}";
    window.NRReducedLogging = true;
  </script>
  <script type="text/javascript"><%= htmlWebpackPlugin.options.inlineNRReduced %></script>
  <!-- /NR -->
```
