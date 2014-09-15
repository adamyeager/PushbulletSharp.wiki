#### PushNoteRequest
    public string device_iden { get; set; }
    public string email { get; set; }
    public string type { get; protected set; }
    public string title { get; set; }
    public string body { get; set; }

#### PushListRequest
    public string device_iden { get; set; }
    public string email { get; set; }
    public string type { get; protected set; }
    public string title { get; set; }
    public List<string> items { get; set; }

#### PushAddressRequest
    public string device_iden { get; set; }
    public string email { get; set; }
    public string type { get; protected set; }
    public string name { get; set; }
    public string address { get; set; }

#### PushLinkRequest
    public string device_iden { get; set; }
    public string email { get; set; }
    public string type { get; protected set; }
    public string title { get; set; }
    public string url { get; set; }
    public string body { get; set; }

#### PushFileRequest
    public string device_iden { get; set; }
    public string email { get; set; }
    public string type { get; protected set; }
    public string file_name { get; set; }
    public string file_type { get; set; }
    public string file_path { get; set; }
    public string file_url { get; set; }
    public string body { get; set; }