---
name: django-expert
description: >
  Django ORM, DRF, signals, migrations, and admin customization.
  Activate when building Django applications or REST APIs with DRF.
origin: SchoolClaude
tools: Read, Write, Edit, Bash
---

# Django Expert

## When to Activate
- Building Django web applications
- Creating REST APIs with Django REST Framework
- Writing complex ORM queries
- Customizing Django admin

## Core Patterns

- **ORM QuerySets**: Lazy evaluation; chain `.filter().exclude().order_by()`; use `select_related` and `prefetch_related`
- **select_related**: Follows FK/OneToOne in single SQL JOIN — use for FK relationships
- **prefetch_related**: Separate query per M2M/reverse FK; creates Python join — use for M2M
- **DRF viewsets**: `ModelViewSet` for full CRUD; `GenericAPIView` for custom; always set `permission_classes`
- **DRF serializers**: `ModelSerializer` with `Meta.fields`; `SerializerMethodField` for computed; `validate_<field>` for custom
- **Signals**: `post_save`, `pre_delete` — use sparingly; creates hidden coupling; prefer explicit method calls
- **Custom manager**: `objects = UserManager()` — add methods like `.active()`, `.admins()` to QuerySet
- **Migration squash**: `squashmigrations` combines early migrations — keep migration history manageable
- **Admin customization**: `list_display`, `search_fields`, `list_filter`, `readonly_fields`, `inlines`
- **Django Channels**: ASGI WebSocket support — `Consumer` classes handle async connections

## Example Usage

```python
# ORM patterns
# N+1 problem — BAD
for post in Post.objects.all():
    print(post.author.name)  # N queries

# Fixed with select_related
for post in Post.objects.select_related('author').all():
    print(post.author.name)  # 1 query

# Complex query
active_users = User.objects.filter(
    is_active=True,
    created_at__gte=timezone.now() - timedelta(days=30)
).annotate(
    post_count=Count('posts')
).filter(
    post_count__gt=0
).order_by('-created_at')[:50]

# DRF Viewset
class PostViewSet(viewsets.ModelViewSet):
    serializer_class = PostSerializer
    permission_classes = [IsAuthenticatedOrReadOnly]
    filter_backends = [DjangoFilterBackend, OrderingFilter]
    filterset_fields = ['status', 'author']
    ordering_fields = ['created_at']

    def get_queryset(self):
        return Post.objects.filter(
            status='published'
        ).select_related('author').prefetch_related('tags')

    def perform_create(self, serializer):
        serializer.save(author=self.request.user)
```

## Key Principles
1. `select_related` and `prefetch_related` eliminate N+1 — profile every view with `django-debug-toolbar`
2. Signals create hidden coupling — use them only for cross-cutting concerns like audit logs
3. Custom managers make business logic queryable — `User.objects.active_with_subscription()`
4. Never delete migration files — squash them instead; dropped migrations break reproducible deployments
5. DRF `permission_classes` default is global from settings — override per viewset for fine-grained control
