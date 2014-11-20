For this example I want to be able to delete attachments for a feature so I'll follow the steps for a new operation and start by going to the REST API documentation. The page of interest is at http://resources.arcgis.com/en/help/arcgis-rest-api/#/Delete_Attachments/02r3000000t6000000/

Now I can see the request and response payloads so I can grab them and paste as JSON into VS to give me

```c#
public class Rootobject
{
    public Deleteattachmentresult[] deleteAttachmentResults { get; set; }
}

public class Deleteattachmentresult
{
    public int objectId { get; set; }
    public object globalId { get; set; }
    public bool success { get; set; }
    public Error error { get; set; }
}

public class Error
{
    public int code { get; set; }
    public string description { get; set; }
}
```

If I tidy that up and use the in built `Error` type I end up with (`PortalReponse` contains the `Error` type so I can just use that)

```c#
[DataContract]
public class DeleteAttachmentsResponse : PortalResponse
{
    [DataMember(Name = "deleteAttachmentResults")]
    public PostAttachmentResult[] DeleteAttachmentResults { get; set; }
}

[DataContract]
public class PostAttachmentResult : PortalResponse
{
    [DataMember(Name = "objectId")]
    public long ObjectID { get; set; }

    [DataMember(Name = "globalId")]
    public string GlobalID { get; set; }

    [DataMember(Name = "success")]
    public bool Success { get; set; }
}
```

Since the request wasn't there I can look at the required parameters and add them to a new class 

```c#
[DataContract]
public class DeleteAttachments : ArcGISServerOperation
{
    const string Operation = "deleteAttachments";

    public DeleteAttachments(string relativeUrl, long objectID)
    {
        Endpoint = (IEndpoint)new ArcGISServerEndpoint(relativeUrl.Trim('/') + string.Format("/{0}/{1}", objectID, Operation));

        AttachmentIds = new List<long>();
    }

    /// <summary>
    /// The IDs of the attachments to be deleted.
    /// </summary>
    [IgnoreDataMember]
    public List<long> AttachmentIds { get; set; }

    [DataMember(Name = "attachmentIds")]
    public string AttachmentIdsValue { get { return AttachmentIds == null || !AttachmentIds.Any() ? "" : string.Join(",", AttachmentIds); } }
}
```

Another important part here is setting the `Endpoint` to the correct value. The documentation showed the correct format so I can add it in the request operation constructor.

Finally we add the method to call the new operation to a gateway

```c#
public class DeleteAttachmentsGateway : SecurePortalGateway
{
    public DeleteAttachmentsGateway(string rootUrl, string username, string password, ISerializer serializer = null)
        : base(rootUrl, username, password, serializer)
    { }

    public Task<DeleteAttachmentsResponse> DeleteAttachments(DeleteAttachments deletes, CancellationToken ct)
    {
        return Post<DeleteAttachmentsResponse, DeleteAttachments>(deletes, ct);
    }

    public Task<DeleteAttachmentsResponse> DeleteAttachments(DeleteAttachments deletes)
    {
        return DeleteAttachments(deletes, CancellationToken.None);
    }
}
```
