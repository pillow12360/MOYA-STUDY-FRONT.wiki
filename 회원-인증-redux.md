# Auth Redux Documentation

## 목차
1. [개요](#개요)
2. [상태 구조](#상태-구조)
3. [액션](#액션)
4. [사용 방법](#사용-방법)
5. [타입 정의](#타입-정의)

## 개요
이 문서는 인증 관련 Redux 상태 관리 로직에 대한 설명. JWT 기반의 사용자 인증을 처리, 로그인과 로그아웃 기능을 제공.

## 상태 구조

### AuthState
```typescript
interface AuthState {
  user: User | null;        // 현재 로그인한 사용자 정보
  token: string | null;     // JWT 토큰
  status: 'idle' | 'loading' | 'succeeded' | 'failed';  // 인증 상태
  error: string | null;     // 에러 메시지
}
```

### User
```typescript
interface User {
  name: string;             // 사용자 이름
  email: string;           // 이메일
  role: 'USER' | 'ADMIN' | 'MANAGER';  // 사용자 역할
  profilePictureUrl: '';   // 프로필 사진 URL
}
```

## 액션

### signinUser
```typescript
// 로그인 액션
signinUser({ email, password })
```
- **파라미터**: 
  - email: string
  - password: string
- **반환값**: 
  - 성공: { user: User; token: string }
  - 실패: error message
- **동작 과정**:
  1. 로그인 API 호출
  2. 토큰을 localStorage에 저장
  3. 토큰으로 사용자 정보 조회
  4. 상태 업데이트

### logout
```typescript
// 로그아웃 액션
logout()
```
- **동작**:
  1. localStorage에서 토큰 제거
  2. 사용자 정보와 토큰 상태 초기화

## 사용 방법

### 로그인
```typescript
import { useDispatch } from 'react-redux';
import { signinUser } from './path/to/AuthSlice';

const LoginComponent = () => {
  const dispatch = useDispatch();

  const handleLogin = async (email: string, password: string) => {
    const result = await dispatch(signinUser({ email, password }));
    if (signinUser.fulfilled.match(result)) {
      // 로그인 성공 처리
    }
  };
};
```

### 로그아웃
```typescript
import { useDispatch } from 'react-redux';
import { logout } from './path/to/AuthSlice';

const LogoutComponent = () => {
  const dispatch = useDispatch();

  const handleLogout = () => {
    dispatch(logout());
  };
};
```

### 인증 상태 확인
```typescript
import { useSelector } from 'react-redux';
import { RootState } from './path/to/store';

const Component = () => {
  const { user, status, error } = useSelector((state: RootState) => state.auth);

  if (status === 'loading') return <Loading />;
  if (error) return <Error message={error} />;
  if (user) return <AuthenticatedContent />;
};
```

## 타입 정의

### Store 타입
```typescript
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

### 상태 변화
- **idle**: 초기 상태
- **loading**: 인증 요청 진행 중
- **succeeded**: 인증 성공
- **failed**: 인증 실패

## 주의사항
1. API 호출 시 `withCredentials: true` 옵션이 설정
2. JWT 토큰은 localStorage에 'jwtToken' 키로 저장
3. 에러 처리는 리덕스 상태의 error 필드를 통해 확인
