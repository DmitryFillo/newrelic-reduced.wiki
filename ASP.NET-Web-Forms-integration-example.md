using NR = NewRelic.Api.Agent.NewRelic;

```c#
void Application_BeginRequest(object sender, EventArgs e)
{
    // NOTE: Disable automatic injection of New Relic Browser snippet.
    // Why is it not implemented via newrelic.config? Because we're using global newrelic.config with
    // license ID and we don't want to override all settings via local file.
    NR.DisableBrowserMonitoring();

    // ...
}

void Application_PostMapRequestHandler(object sender, EventArgs e)
{
    if (HttpContext.Current.CurrentHandler is Page page)
    {
        page.PreRenderComplete += AddNewRelicBrowserMonitoringPluginOnPageRenderComplete;
    }
}

private void AddNewRelicBrowserMonitoringPluginOnPageRenderComplete(object sender, EventArgs e)
{
    var page = (Page)sender;

    // settings
    var id = ConfigurationManager.AppSettings["NewRelicBrowser.ID"];
    var key = ConfigurationManager.AppSettings["NewRelicBrowser.Key"];
    var factor = ConfigurationManager.AppSettings["NewRelicBrowser.EnableForPercentOfUsers"];
    var nrReducedVersion = ConfigurationManager.AppSettings["NewRelicBrowser.NRReducedVersion"];

    // add newrelic-reduced plugin
    var scriptNewRelic = $"<script src=\"https://cdn.jsdelivr.net/npm/newrelic-reduced@{nrReducedVersion}/lib/index.js\"></script>";
    page.Header?.Controls.AddAt(0, new LiteralControl(scriptNewRelic));

    // add settings js code
    var scriptSettings = $@"
        <script type=""text/javascript"">
            window.NRReducedID = ""{id}"";
            window.NRReducedKey = ""{key}"";
            window.NRReducedFactor = ""{factor}"";
        </script>
    ";
    page.Header?.Controls.AddAt(0, new LiteralControl(scriptSettings));
}
```