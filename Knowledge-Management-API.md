Reads articles as users see them in the knowledge portal (search, featured and most viewed lists, the rendered article content and attachments), taking knowledge base and user criteria permissions into account. Use the Table API (`Get-SNOWObject -Table kb_knowledge`) to read or update the article records themselves.  
Requires the Knowledge API (sn_km_api) plugin.

```powershell
Get-SNOWKnowledgeArticle -Search "vpn" -Filter "workflow_state=published" -Limit 5
Get-SNOWKnowledgeArticle -Featured
Get-SNOWKnowledgeArticle -MostViewed -Limit 10

#Full article content and attachments
$Article = Get-SNOWKnowledgeArticle -Article "KB0010001"
$Article.content
$Article.attachments | Get-SNOWKnowledgeArticleAttachment -Article $Article.sys_id -OutFile { "C:\temp\$($_.file_name)" }
```

Things to know:
- Search only returns published articles, drafts are left out.
- `attachments` is only filled in when the article's Display attachments field (`display_attachments`) is true.
