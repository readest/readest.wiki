This page outlines the database schema used in the Readest Sync API to store and manage user data, including synchronization of reading progress, bookmarks, notes, and preferences across devices.

```sql
CREATE TABLE public.books (
  user_id UUID REFERENCES auth.users (id) ON DELETE CASCADE,
  book_hash TEXT NOT NULL,
  format TEXT,  -- 'EPUB' | 'PDF' | 'MOBI' | 'CBZ' | 'FB2' | 'FBZ'
  title TEXT,
  author TEXT,
  "group" TEXT,
  tags TEXT[],
  
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  deleted_at TIMESTAMP WITH TIME ZONE NULL,
  
  PRIMARY KEY (user_id, book_hash)
);

ALTER TABLE public.books ENABLE ROW LEVEL SECURITY;

CREATE POLICY select_books ON public.books
  FOR SELECT to authenticated USING ((select auth.uid()) = user_id);
CREATE POLICY insert_books ON public.books
  FOR INSERT to authenticated WITH CHECK ((select auth.uid()) = user_id);
CREATE POLICY update_books ON public.books
  FOR UPDATE to authenticated USING ((select auth.uid()) = user_id);
CREATE POLICY delete_books ON public.books
  FOR DELETE to authenticated USING ((select auth.uid()) = user_id);
```

```sql
CREATE TABLE public.book_configs (
  user_id UUID REFERENCES auth.users (id) ON DELETE CASCADE,
  book_hash TEXT NOT NULL,
  
  location TEXT,
  progress JSONB,
  search_config JSONB,
  view_settings JSONB,
  
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  deleted_at TIMESTAMP WITH TIME ZONE NULL,
  
  PRIMARY KEY (user_id, book_hash)
);

ALTER TABLE public.book_configs ENABLE ROW LEVEL SECURITY;

CREATE POLICY select_book_configs ON public.book_configs
  FOR SELECT to authenticated USING ((select auth.uid()) = user_id);
CREATE POLICY insert_book_configs ON public.book_configs
  FOR INSERT to authenticated WITH CHECK ((select auth.uid()) = user_id);
CREATE POLICY update_book_configs ON public.book_configs
  FOR UPDATE to authenticated USING ((select auth.uid()) = user_id);
CREATE POLICY delete_book_configs ON public.book_configs
  FOR DELETE to authenticated USING ((select auth.uid()) = user_id);
```

```sql
CREATE TABLE public.book_notes (
  user_id UUID REFERENCES auth.users (id) ON DELETE CASCADE,
  book_hash TEXT NOT NULL,
  id TEXT NOT NULL,
  
  type TEXT,  -- 'bookmark' | 'annotation' | 'excerpt'
  cfi TEXT,
  text TEXT,
  style TEXT, -- 'highlight', 'underline', 'squiggly'
  color TEXT, -- 'red', 'yellow', 'green', 'blue', 'violet'
  note TEXT,
  
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  deleted_at TIMESTAMP WITH TIME ZONE NULL,
  
  PRIMARY KEY (user_id, book_hash, id)
);

ALTER TABLE public.book_notes ENABLE ROW LEVEL SECURITY;

CREATE POLICY select_book_notes ON public.book_notes
  FOR SELECT to authenticated USING ((select auth.uid()) = user_id);
CREATE POLICY insert_book_notes ON public.book_notes
  FOR INSERT to authenticated WITH CHECK ((select auth.uid()) = user_id);
CREATE POLICY update_book_notes ON public.book_notes
  FOR UPDATE to authenticated USING ((select auth.uid()) = user_id);
CREATE POLICY delete_book_notes ON public.book_notes
  FOR DELETE to authenticated USING ((select auth.uid()) = user_id);
```

This schema supports all core functionalities of the Readest Sync API, enabling efficient, scalable synchronization for users across devices. For any modifications or suggestions, feel free to contribute to this page.