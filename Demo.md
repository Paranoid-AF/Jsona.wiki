# Demo
## Code
```
#include "Jsona/Jsona"
void PluginInit(){
  g_Module.ScriptInfo.SetAuthor("Paranoid_AF");
  g_Module.ScriptInfo.SetContactInfo("https://github.com/Paranoid-AF");
  string test = "{\"date\":\"20191223\",\"articles\":[{\"id\":12,\"title\":\"We're out of beta!\",\"category\":0},{\"id\":13,\"title\":\"The cake is a lie!\",\"category\":1}]}";
  g_Game.AlertMessage(at_console, test+"\n");
  Jsona::Value@ val = Jsona::parse(test);
  dictionary@ root = dictionary(val);
  root["homepage"] = Jsona::Value("https://github.com/Paranoid-AF");
  root["age"] = Jsona::Value(19);
  Jsona::Value@ valInner = val["date"];
  if(valInner.type() == Jsona::STRING_VALUE){
    valInner.set(string(valInner) + " but whatever.");
  }
  val["articles"]["0"]["title"] = Jsona::Value("Actually, no.");
  g_Game.AlertMessage(at_console, string(val["articles"]["1"]["title"])+"\n");
  g_Game.AlertMessage(at_console, Jsona::stringify(val)+"\n");
}
```

## Original Value
```
{
  "date":"20191223",
  "articles":
  [
    {
      "id":12,
      "title":"We're out of beta!",
      "category":0
      },
    {
      "id":13,
      "title":"The cake is a lie!",
      "category":1
    }
  ]
}
```

## Output (stylised)
```
The cake is a lie!
{
  "age":19,
  "articles":
  [
    {
      "category":0,
      "id":12,
      "title":"Actually, no."
    },
    {
      "category":1,
      "id":13,
      "title":"The cake is a lie!"
    }
  ],
  "date":"20191223 but whatever.",
  "homepage":"https://github.com/Paranoid-AF"
}
```