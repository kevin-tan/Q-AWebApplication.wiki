## Displaying the full json with all attributes
- When you have a `@OneToOne`, `@OneToMany `annotation on object fields in a model, and those objects also have annotation `@OneToOne`, `@ManyToOne` referenced in the object iteself. We require the `@JsonIgnore` to break the infinite cycle between the two dependencies, this is to say, we usually place this annotation on the smallest dependent one. (Below is an example)

Say we have a ForumPost entity, this has an Reply object with an annotation `@OneToMany` (meaning many Reply maps to only a single ForumPost)
```
@Entity
public class ForumPost {
   @OneToMany
   private Set<Reply> reply;
   public ForumPost(){ //for JPA only
   }
}
```
```
@Entity
public class Reply{
   @ManyToOne
   private Reply reply;
   public Reply(){ //for JPA only
   }
}
```
This is infinite loop if there is a GET request on a ForumPost entity. In order to stop this loop, we will add the `@JsonIgnore` in the Reply object on the ForumPost field because it is the last object before looping back to the beginning.
```
@Entity
public class Reply{
   @ManyToOne
   @JsonIgnore
   private ForumPost forumPost;
   public Reply(){ //for JPA only
   }
}
```
Another important thing to remember is to give a `mappedBy =""` attribute to a `@OneToMany` annotation, this will let MySQL know what the many objects will be mapped with. If not given, MySQL will generate a new empty table taht will never be filled.
## Connecting to front-end
- All the `@RestController` will require a `@CrossOrigin` to allow the front-end application to request/modify the database.
