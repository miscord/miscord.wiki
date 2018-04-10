If you want to map multiple channels to one Facebook chat, you can use custom mapping. (`custom` in the config)  
Format: `"<facebook thread id>": "<discord channel name or id>"`  
Example:  
```javascript
custom: {
  "100015962055831": "chat",
  "100015872888779": "backup"
}
```  
Enviromental variable (`MISCORD_CUSTOM`): `100015962055831:chat,100015872888779:backup`
