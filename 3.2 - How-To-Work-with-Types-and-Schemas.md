

## Workflow

1. **Server developer changes DTO:**
   ```typescript
   // server/src/modules/sessions/dto/...
   export class SessionDto {
     @ApiProperty()
     newField: string; // Added new field
   }
   ```

2. **Client developer regenerates types:**
   ```bash
   cd client
   npm run generate:api-types
   ```

3. **TypeScript shows errors where updates needed:**
   ```typescript
   // TypeScript error: Property 'newField' is missing
   const session: Session = { ... };
   ```

4. **Fix errors and commit both changes:**
   - Server DTO changes
   - Generated types (if committed)
   - Client code using new field
