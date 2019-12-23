# Demo
## Code
```
#include "Jsona/Jsona"
void PluginInit(){
  g_Module.ScriptInfo.SetAuthor("Paranoid_AF");
  g_Module.ScriptInfo.SetContactInfo("https://github.com/Paranoid-AF");
  string test = "{\"date\":\"20191223\",\"articles\":[{\"id\":12,\"title\":\"We're out of beta!\",\"category\":0},{\"id\":13,\"title\":\"The cake is a lie!\",\"category\":1}]}";
  Jsona psr;
  g_Game.AlertMessage(at_console, test+"\n");
  JsonaValue@ val = psr.parse(test);
  dictionary@ root = val.getObject();
  root["homepage"] = JsonaValue("https://github.com/Paranoid-AF");
  root["age"] = JsonaValue(19);
  JsonaValue@ valInner = val["date"];
  if(valInner.type() == STRING_VALUE){
    valInner.set(valInner.getString() + " but whatever.");
  }
  val["articles"]["0"]["title"] = JsonaValue("Actually, no.");
  g_Game.AlertMessage(at_console, (val["articles"]["1"]["title"]).getString()+"\n");
  g_Game.AlertMessage(at_console, psr.stringify(val)+"\n");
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