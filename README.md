# Kubernetes Debugging Challenge

## Scenario
A 3-tier tips application has been deployed but nothing works end-to-end. The frontend should display helpful DevOps tips from the database, with a view counter that increments each time. Multiple issues are preventing the application from functioning correctly.

## Application Architecture
```
Frontend (React/Nginx) → Backend (Node.js/Python) → Database (PostgreSQL)
```

The application displays helpful tips with a view counter:
- Database stores tips and tracks how many times each tip has been viewed
- Backend API fetches tips and increments the counter
- Frontend displays the tip and view count

## Your Task
Debug and fix all issues in this Kubernetes deployment. The application should be fully functional when you're done.

## Success Criteria
- Frontend accessible at http://localhost:30080 and displays tips
- Backend API returns tips from database at /api/tips
- Database contains sample tips data
- View counter increments when tips are accessed
- All pods in Running state with 0 restarts
- End-to-end data flow works: DB → Backend → Frontend

## Getting Started
1. Ensure you have a local Kubernetes cluster running (minikube, kind, or Docker Desktop)
2. Apply the manifests: `kubectl apply -f .`
3. Start debugging!

## Testing the Application
Once working, you should be able to:
```bash
# Access the frontend
curl http://localhost:30080

# Test the backend API directly
curl http://localhost:30080/api/tips

# Verify database has data
kubectl exec -n webapp <postgres-pod> -- psql -U appuser -d appdb -c "SELECT * FROM tips;"
```

## Allowed Resources
- kubectl documentation
- Kubernetes official docs
- Google/Stack Overflow

## Time Limit
90 minutes
