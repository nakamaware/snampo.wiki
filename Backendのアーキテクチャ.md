# Backend Architecture

このドキュメントでは、`backend/app` ディレクトリのアーキテクチャを解説します。

## 目次

1. [このドキュメントの読み方](#このドキュメントの読み方)
2. [クイックスタート](#クイックスタート) - まず全体像を掴む
3. [各レイヤーの役割](#各レイヤーの役割) - 4層それぞれの詳細
4. [採用している設計パターン](#採用している設計パターン) - 使用しているパターンの解説
5. [付録: 前提知識](#付録-前提知識)
   - [なぜソフトウェアアーキテクチャを考えるのか](#なぜソフトウェアアーキテクチャを考えるのか) - そもそもの動機
   - [Clean Architecture とは](#clean-architecture-とは) - 依存関係の管理
   - [DDD（ドメイン駆動設計）とは](#dddドメイン駆動設計とは) - ビジネスをコードで表現
   - [Clean Architecture と他のアーキテクチャの比較](#clean-architecture-と他のアーキテクチャの比較) - MVC、レイヤード等との違い

## このドキュメントの読み方

### 初めて読む方へ

1. **まず「クイックスタート」を読む** - ディレクトリ構成とリクエストの流れを把握
2. **次に「各レイヤーの役割」を読む** - 各層が何をしているか理解
3. **必要に応じて「設計パターン」を参照** - なぜそうなっているかを深掘り
4. **概念がわからなければ「付録」へ** - Clean ArchitectureやDDDの基礎を確認 ← `余裕があればここから読むと理解しやすいと思います`

### すでに Clean Architecture を知っている方へ

- 「クイックスタート」でプロジェクト固有の構成を確認
- `[!WARNING]` や `[!TIP]` のcalloutで本プロジェクト独自の設計を確認

## クイックスタート

### ディレクトリ構成

```
backend/app/
├── domain/                 # Domain Layer（最も内側）
│   ├── value_objects/      # 値オブジェクト
│   ├── services/           # ドメインサービス
│   └── exceptions/         # ドメイン例外
├── application/            # Application Layer
│   ├── usecases/           # ユースケース
│   └── gateway_interfaces/ # Gatewayインターフェース（Port）
├── api/                    # Adapters Layer（API層）
│   ├── routes/             # FastAPI ルーター
│   ├── schemas/            # リクエスト/レスポンススキーマ
│   └── openapi.py          # OpenAPI設定
├── infrastructure/         # Infrastructure Layer（最も外側）
│   ├── gateways/           # Gateway実装（Adapter）
│   └── mappers/            # データ変換ユーティリティ
├── container.py            # DIコンテナ設定
├── config.py               # 設定・環境変数
└── main.py                 # エントリーポイント
```

### リクエストフロー

`/route` エンドポイントの処理フローを見てみましょう。

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Router
    participant U as UseCase
    participant G as Gateway
    participant API as Google Maps API

    C->>R: GET /route
    R->>U: execute(coordinate, radius)
    
    U->>U: generate_random_point()
    U->>G: get_directions()
    G->>API: HTTP Request
    API-->>G: Response
    G-->>U: Coordinates
    
    U->>G: get_street_view_metadata()
    G->>API: HTTP Request
    API-->>G: Response
    G-->>U: StreetViewMetadata
    
    U-->>R: RouteResultDto
    R-->>C: RouteResponse JSON
```

### アーキテクチャ概要

本プロジェクトは **4層構造** を採用しています。

```mermaid
flowchart TB
    subgraph ext [External]
        Client[HTTP Client]
        GoogleAPI[Google Maps API]
    end

    subgraph app [backend/app]
        direction TB
        
        subgraph adapters ["Adapters Layer (API)"]
            API[API Routes]
        end
        
        subgraph application [Application Layer]
            UseCase[UseCases]
            GatewayIf[Gateway Interface]
        end
        
        subgraph domain [Domain Layer]
            VO[Value Objects]
            DomainSvc[Domain Services]
            Exceptions[Exceptions]
        end
        
        subgraph infra [Infrastructure Layer]
            GatewayImpl[Gateway Impl]
        end
    end

    Client --> API
    API --> UseCase
    UseCase --> GatewayIf
    GatewayImpl -.implements.-> GatewayIf
    GatewayImpl --> GoogleAPI
    
    UseCase --> VO
    UseCase --> DomainSvc
    GatewayImpl --> VO
```

### 依存関係のルール

**原則**: 一つ内側（下）の層への依存のみ許可

```
外側（変わりやすい）
    ┌─────────────────────────┐
    │   Infrastructure Layer  │  ← 外部APIとの通信、Gateway実装
    └───────────┬─────────────┘
                │ OK (1層内側)
                ▼
    ┌─────────────────────────┐
    │     Adapters Layer      │  ← HTTP（API層のみ）
    └───────────┬─────────────┘
                │ OK (1層内側)
                ▼
    ┌─────────────────────────┐
    │    Application Layer    │  ← ユースケース
    └───────────┬─────────────┘
                │ OK (1層内側)
                ▼
    ┌─────────────────────────┐
    │      Domain Layer       │  ← ビジネスルール
    └─────────────────────────┘
内側（安定）
```

> [!NOTE]
> **Gateway実装の配置について**
>
> 一般的なClean Architectureでは、Gateway実装は **Adapters層（Interface Adapters層）** に配置されます。
> 本プロジェクトでは、Gateway実装を **Infrastructure層** に配置しています。
>
> **一般的な構成**:
> ```
> Adapters層: Gateway実装（HTTP通信も担当）
> Infrastructure層: 外部ライブラリの設定、DB接続など
> ```
>
> **本プロジェクトの構成**:
> ```
> Adapters層（API層）: HTTPエンドポイント、スキーマ定義のみ
> Infrastructure層: Gateway実装（HTTP通信も担当）
> ```
>
> **なぜこうしているか**:
> - Gateway実装が外部APIとの通信を直接担当しているため、Infrastructure層に配置
> - API層とGateway実装を分離することで、責務が明確になる
> - 将来的にGateway実装をAdapters層に移動することも可能

> [!WARNING]
> **例外: Domain層のオブジェクト**
>
> 一般的なClean Architectureでは「1層内側への依存のみ」が厳格に適用されます。
> 本プロジェクトでは、**Value Object や Exception などの Domain層オブジェクトに限り、全層からの直接参照を許可**しています。
>
> ```python
> # Infrastructure層でもDomain層の値オブジェクトを直接使用
> from app.domain.value_objects import Coordinate, ImageSize
> from app.domain.exceptions import ExternalServiceError
> ```
>
> **なぜこうしているか**:
> - `Coordinate` を全層で使うことで、座標の表現が統一される
> - `ExternalServiceError` を全層で使うことで、エラーハンドリングが一貫する
> - 層をまたぐたびにDTOへの変換を行う冗長さを避けられる

## 各レイヤーの役割

### Domain Layer（最も内側）

**ビジネスルールの中核**を担います。他のレイヤーに依存しません。

#### 特徴

- フレームワーク（FastAPI等）に依存しない純粋なPythonコード
- 外部サービス（Google Maps API等）の存在を知らない
- アプリケーションの「何をするか」ではなく「何であるか」を表現

#### ディレクトリ構成

| ディレクトリ     | 役割             | 例                                    |
| ---------------- | ---------------- | ------------------------------------- |
| `value_objects/` | 不変のデータ型   | `Coordinate`, `ImageSize`             |
| `services/`      | ドメインロジック | `route_service`, `coordinate_service` |
| `exceptions/`    | ドメイン例外     | `ExternalServiceError`                |

#### コード例

```python
# domain/value_objects/coordinate.py
class Coordinate(BaseModel):
    """座標を表す値オブジェクト"""
    
    model_config = ConfigDict(frozen=True)
    
    latitude: float = Field(
        ge=-90.0,
        le=90.0,
        description="緯度の値 (-90から90の範囲)",
    )
    longitude: float = Field(
        ge=-180.0,
        le=180.0,
        description="経度の値 (-180から180の範囲)",
    )

    def to_float_tuple(self) -> tuple[float, float]:
        """floatのタプルに変換"""
        return (self.latitude, self.longitude)
```

```python
# domain/services/route_service.py
def calculate_midpoint(route_coordinates: list[Coordinate]) -> Coordinate:
    """ルートの中間地点を計算（純粋なビジネスロジック）"""
    midpoint_index = len(route_coordinates) // 2
    return route_coordinates[midpoint_index]
```

### Application Layer

**ユースケース（ビジネスフロー）** を実装します。「アプリケーションが何をするか」を定義します。

#### 特徴

- ユースケースごとに1クラス（単一責任）
- Domain層のオブジェクトとサービスを組み合わせてフローを構築
- 外部サービスへの依存は**インターフェース経由**（実装詳細を知らない）

#### ディレクトリ構成

| ディレクトリ          | 役割                                       | 例                     |
| --------------------- | ------------------------------------------ | ---------------------- |
| `usecases/`           | ビジネスフローの調整                       | `GenerateRouteUseCase` |
| `gateway_interfaces/` | 外部サービスへのポート（インターフェース） | `GoogleMapsGateway`    |

#### コード例

```python
# application/gateway_interfaces/google_maps_gateway.py
class GoogleMapsGateway(ABC):
    """外部サービスへのポート（インターフェース）"""
    
    @abstractmethod
    def get_directions(self, origin: Coordinate, destination: Coordinate) -> tuple[list[Coordinate], str]:
        """ルート情報を取得（実装方法は知らない）"""
        ...
```

```python
# application/usecases/generate_route_usecase.py
class GenerateRouteUseCase:
    """ルート生成ユースケース"""
    
    @inject
    def __init__(self, google_maps_gateway: GoogleMapsGateway):
        # インターフェースに依存（実装には依存しない）
        self.google_maps_gateway = google_maps_gateway

    def execute(self, current_coordinate: Coordinate, radius_m: float) -> RouteResultDto:
        # 1. ランダムな目的地を生成（Domain Service）
        destination = coordinate_service.generate_random_point(current_coordinate, radius_m)
        
        # 2. ルートを取得（Gateway経由）
        route_coordinates, polyline = self.google_maps_gateway.get_directions(
            current_coordinate, destination
        )
        
        # 3. 中間地点を計算（Domain Service）
        midpoint = route_service.calculate_midpoint(route_coordinates)
        
        # 4. 結果を返す
        return RouteResultDto(...)
```

### Adapters Layer（API層）

**外部との境界**を担当します。外部からの入力を内部形式に変換し、内部の出力を外部形式に変換します。

> [!NOTE]
> **Adapters層の範囲について**
>
> 一般的なClean Architectureでは、Adapters層（Interface Adapters層）には以下が含まれます：
> - HTTPエンドポイント（Controller）
> - Gateway実装（外部サービスへのアダプター）
> - データベースアクセスの実装
>
> 本プロジェクトでは、Adapters層は **API層のみ** となっており、Gateway実装はInfrastructure層に配置しています。
> これは、Gateway実装が外部APIとのHTTP通信を直接担当しているためです。

#### 特徴

- HTTPリクエスト/レスポンスの処理
- FastAPIルーターとスキーマ定義
- Application層のUseCaseを呼び出し

#### ディレクトリ構成

| ディレクトリ     | 役割                          | 例              |
| ---------------- | ----------------------------- | --------------- |
| `api/routes/`    | HTTPエンドポイント            | `/route`        |
| `api/schemas/`   | リクエスト/レスポンススキーマ | `RouteResponse` |
| `api/openapi.py` | OpenAPIスキーマ設定           |                 |

#### コード例

```python
# api/routes/route.py
@router.get("/route")
def route(
    current_lat: float = Query(...),
    current_lng: float = Query(...),
    radius: float = Query(...),
    usecase: GenerateRouteUseCase = Depends(get_generate_route_usecase),
) -> RouteResponse:
    # 1. 入力をDomain層の値オブジェクトに変換
    current_coordinate = Coordinate(latitude=current_lat, longitude=current_lng)
    
    # 2. UseCaseを実行
    result = usecase.execute(current_coordinate, radius)
    
    # 3. 結果をAPIスキーマに変換して返す
    return RouteResponse.from_dto(result)
```

### Infrastructure Layer（最も外側）

**外部サービスとの通信**を実装します。HTTP通信、DB接続など技術的な詳細を担当します。

> [!NOTE]
> **Gateway実装の配置について**
>
> 一般的なClean Architectureでは、Gateway実装は **Adapters層（Interface Adapters層）** に配置されますが、
> 本プロジェクトでは **Infrastructure層** に配置しています。
> Gateway実装が外部APIとのHTTP通信を直接担当しているため、技術的な詳細を扱うInfrastructure層に配置しています。

#### 特徴

- 実際のHTTPリクエストを発行
- 外部ライブラリ（requests等）に依存
- エラーをDomain層の例外に変換
- Application層のGatewayインターフェースを実装

#### ディレクトリ構成

| ディレクトリ | 役割                          | 例                      |
| ------------ | ----------------------------- | ----------------------- |
| `gateways/`  | Gatewayインターフェースの実装 | `GoogleMapsGatewayImpl` |
| `mappers/`   | データ変換ユーティリティ      | `polyline_mapper`       |

#### コード例

```python
# infrastructure/gateways/google_maps_gateway_impl.py
class GoogleMapsGatewayImpl(GoogleMapsGateway):
    """Application層のGatewayインターフェースを実装"""

    def get_directions(self, origin: Coordinate, destination: Coordinate) -> tuple[list[Coordinate], str]:
        # 座標を文字列に変換
        origin_str = f"{origin.latitude},{origin.longitude}"
        destination_str = f"{destination.latitude},{destination.longitude}"
        
        # HTTPリクエストを発行
        data = self._fetch_directions(origin_str, destination_str)
        
        # レスポンスをDomain層のオブジェクトに変換
        route_coordinates = self._parse_response(data)
        return route_coordinates, overview_polyline

    def _fetch_directions(self, origin: str, destination: str) -> dict:
        url = "https://maps.googleapis.com/maps/api/directions/json"
        params = {"origin": origin, "destination": destination, "key": GOOGLE_API_KEY}

        try:
            response = requests.get(url, params=params, timeout=REQUEST_TIMEOUT_SECONDS)
            response.raise_for_status()
            return response.json()
        except Timeout as e:
            # 技術的なエラーをDomain層の例外に変換
            raise ExternalServiceTimeoutError(
                "Request timeout: Failed to retrieve directions",
                service_name="Directions API",
            ) from e
```

### レイヤー間の関係まとめ

```mermaid
flowchart TB
    subgraph infra [Infrastructure Layer]
        Gateway[GoogleMapsGatewayImpl]
    end
    
    subgraph adapters ["Adapters Layer (API)"]
        Router[API Router]
    end
    
    subgraph application [Application Layer]
        UseCase[GenerateRouteUseCase]
        GatewayIf[GoogleMapsGateway]
    end
    
    subgraph domain [Domain Layer]
        VO[Coordinate]
        DomainSvc[route_service]
    end
    
    Router -->|calls| UseCase
    UseCase -->|uses| GatewayIf
    UseCase -->|uses| VO
    UseCase -->|uses| DomainSvc
    Gateway -.implements.-> GatewayIf
```

## 採用している設計パターン

### 1. 値オブジェクト（Value Object）

#### 概要

**値オブジェクト**は、値そのものに意味があり、同一性（ID）を持たないオブジェクトです。
プリミティブ型（`float`, `str`など）の代わりに使用し、ドメインの概念を型として表現します。

#### 値オブジェクトの特徴

| 特徴              | 説明                               |
| ----------------- | ---------------------------------- |
| 不変（Immutable） | 一度作成したら変更できない         |
| 等価性は値で判断  | 同じ値なら同じオブジェクトとみなす |
| 自己検証          | 生成時にバリデーションを行う       |
| 副作用がない      | メソッドは新しいオブジェクトを返す |

#### 本プロジェクトでの使用例

```python
# domain/value_objects/coordinate.py
class Coordinate(BaseModel):
    """座標を表す値オブジェクト（緯度+経度）"""
    
    model_config = ConfigDict(frozen=True)  # frozen=True で不変に

    latitude: float = Field(
        ge=-90.0,
        le=90.0,
        description="緯度の値 (-90から90の範囲)",
    )
    longitude: float = Field(
        ge=-180.0,
        le=180.0,
        description="経度の値 (-180から180の範囲)",
    )

    def to_float_tuple(self) -> tuple[float, float]:
        """floatのタプルに変換"""
        return (self.latitude, self.longitude)
```

> [!NOTE]
> **値オブジェクトの実装について**
>
> 一般的なClean ArchitectureやDDDでは、値オブジェクトは **`@dataclass(frozen=True)`** で実装されることが多いです。
> 本プロジェクトでは、値オブジェクトを **Pydanticの`BaseModel`** として実装しています。
>
> **なぜPydanticを使うか**:
> - `Field`によるバリデーションが自動的に実行される
> - 型安全性が向上する
> - FastAPIとの統合が容易（APIスキーマとしても使用可能）
> - `frozen=True`で不変性を保証できる
>
> **一般的な実装**:
> ```python
> @dataclass(frozen=True)
> class Coordinate:
>     latitude: float
>     longitude: float
>     
>     def __post_init__(self):
>         if not (-90.0 <= self.latitude <= 90.0):
>             raise ValueError(...)
> ```
>
> **本プロジェクトの実装**:
> ```python
> class Coordinate(BaseModel):
>     model_config = ConfigDict(frozen=True)
>     latitude: float = Field(ge=-90.0, le=90.0)
>     longitude: float = Field(ge=-180.0, le=180.0)
> ```

#### 利点

- **型安全**: `float` ではなく `Coordinate` 型を使うことで、座標の意味が明確になる
- **バリデーション強制**: 不正な値（緯度=999など）はオブジェクト生成時に弾かれる（PydanticのFieldによるバリデーション）
- **ドメイン知識の表現**: コードが業務用語で書かれ、読みやすくなる

```python
# Bad: プリミティブ型
def get_route(lat: float, lng: float):  # 引数の順序を間違えやすい
    pass

# Good: 値オブジェクト
def get_route(coordinate: Coordinate):  # 意図が明確
    pass
```

### 2. ポート＆アダプター（Ports & Adapters）

#### 概要

**ポート＆アダプター**（別名: ヘキサゴナルアーキテクチャ）は、アプリケーションのコア（ビジネスロジック）を外部の技術的な詳細から分離するパターンです。

#### 用語の定義

| 用語                      | 役割                                                   | 本プロジェクトでの例    |
| ------------------------- | ------------------------------------------------------ | ----------------------- |
| **Port（ポート）**        | アプリケーションが外部と通信するためのインターフェース | `GoogleMapsGateway`     |
| **Adapter（アダプター）** | ポートの具体的な実装                                   | `GoogleMapsGatewayImpl` |

#### 仕組み

```mermaid
flowchart LR
    subgraph core [アプリケーションコア]
        UC[UseCase]
        Port[Port - インターフェース]
    end
    
    subgraph outside [外部]
        Adapter[Adapter - 実装]
        External[外部サービス]
    end
    
    UC -->|依存| Port
    Adapter -.->|実装| Port
    Adapter --> External
```

**ポイント**: UseCaseはPortに依存し、Adapterの存在を知りません。これにより：
- UseCaseは「何をするか」だけを知っている（例: ルートを取得する）
- Adapterは「どうやるか」を知っている（例: Google Maps APIを呼ぶ）

#### 本プロジェクトでの使用例

```python
# Port: Application層で定義（application/gateway_interfaces/）
class GoogleMapsGateway(ABC):
    @abstractmethod
    def get_directions(self, origin: Coordinate, destination: Coordinate) -> tuple[list[Coordinate], str]:
        """ルートを取得する（方法は問わない）"""
        ...

# Adapter: Infrastructure層で実装（infrastructure/gateways/）
class GoogleMapsGatewayImpl(GoogleMapsGateway):
    def get_directions(self, origin: Coordinate, destination: Coordinate) -> tuple[list[Coordinate], str]:
        """Google Maps APIを使ってルートを取得する"""
        # 具体的な実装...
```

> [!NOTE]
> **Adapterの配置について**
>
> 一般的なClean Architectureでは、Adapter（Gateway実装）は **Adapters層（Interface Adapters層）** に配置されます。
> 本プロジェクトでは、Gateway実装を **Infrastructure層** に配置しています。
>
> **一般的な構成**:
> ```
> Adapters層: Gateway実装（外部サービスへのアダプター）
> Infrastructure層: 外部ライブラリの設定、DB接続など
> ```
>
> **本プロジェクトの構成**:
> ```
> Adapters層（API層）: HTTPエンドポイント、スキーマ定義のみ
> Infrastructure層: Gateway実装（HTTP通信も担当）
> ```
>
> Gateway実装が外部APIとのHTTP通信を直接担当しているため、技術的な詳細を扱うInfrastructure層に配置しています。

#### 利点

- **テスト容易性**: UseCaseのテスト時にモックAdapterを注入できる
- **交換可能性**: Google Maps → 別の地図サービスに変更しても、UseCaseは修正不要
- **関心の分離**: ビジネスロジックと技術的な詳細が分離される

### 3. 依存性注入（Dependency Injection）

#### 概要

**依存性注入（DI）** は、オブジェクトが必要とする依存オブジェクトを外部から注入するパターンです。
オブジェクト自身が依存オブジェクトを生成するのではなく、外部から渡されることで疎結合を実現します。

#### DIなしの場合の問題

```python
# Bad: UseCase内で実装を直接生成
class GenerateRouteUseCase:
    def __init__(self):
        # 具体的な実装に依存してしまう
        self.gateway = GoogleMapsGatewayImpl()  # ← テスト時に差し替えられない
```

#### DIありの場合

```python
# Good: インターフェースを受け取る
class GenerateRouteUseCase:
    @inject  # injectorライブラリのデコレータ
    def __init__(self, gateway: GoogleMapsGateway):  # インターフェースに依存
        self.gateway = gateway  # ← 外部から注入される
```

#### DIコンテナの設定

`container.py` でインターフェースと実装の紐付けを一元管理します。

```mermaid
flowchart TB
    subgraph container [container.py]
        Bind[DIコンテナ]
    end
    
    subgraph interfaces [インターフェース]
        GatewayIf[GoogleMapsGateway]
    end
    
    subgraph implementations [実装]
        GatewayImpl[GoogleMapsGatewayImpl]
    end
    
    Bind -->|バインド| GatewayIf
    GatewayImpl -.->|実装| GatewayIf
```

```python
# container.py
def create_container() -> Injector:
    injector = Injector()
    # インターフェース → 実装 のバインド
    injector.binder.bind(GoogleMapsGateway, to=GoogleMapsGatewayImpl)
    return injector
```

#### テスト時のモック注入

```python
# tests/app/application/test_generate_route_usecase.py
class TestGenerateRouteUseCase:
    def test_execute(self):
        # モックを作成
        mock_gateway = Mock(spec=GoogleMapsGateway)
        mock_gateway.get_directions.return_value = ([...], "polyline")

        # モックを注入してUseCaseをテスト
        usecase = GenerateRouteUseCase(google_maps_gateway=mock_gateway)
        result = usecase.execute(coordinate, radius)

        # 実際のGoogle Maps APIは呼ばれない
        mock_gateway.get_directions.assert_called_once()
```

#### 利点

| 利点           | 説明                                   |
| -------------- | -------------------------------------- |
| テスト容易性   | モックを注入してユニットテストが書ける |
| 疎結合         | 実装の変更がUseCaseに影響しない        |
| 設定の一元管理 | 依存関係の紐付けが`container.py`に集約 |
| 実行時の柔軟性 | 環境に応じて異なる実装を注入可能       |

### 4. 独自例外（Custom Exception）

#### 概要

**独自例外**は、ドメイン固有のエラーを表現するための例外クラスです。
技術的なエラー（`requests.Timeout`など）をドメインの言葉で表現し直すことで、エラーハンドリングを一貫させます。

#### 例外の階層構造

```mermaid
flowchart TB
    Exception --> ExternalServiceError
    ExternalServiceError --> ExternalServiceTimeoutError
    ExternalServiceError --> ExternalServiceValidationError
    Exception --> RouteGenerationError
```

| 例外クラス                       | 用途                                 | 発生場所              |
| -------------------------------- | ------------------------------------ | --------------------- |
| `ExternalServiceError`           | 外部サービスの一般的なエラー         | Infrastructure層      |
| `ExternalServiceTimeoutError`    | タイムアウトエラー                   | Infrastructure層      |
| `ExternalServiceValidationError` | レスポンスが無効または不完全         | Adapters層（Gateway） |
| `RouteGenerationError`           | ルート生成の失敗（リトライ上限など） | Application層         |

#### 本プロジェクトでの使用例

```python
# domain/exceptions/external_service.py
class ExternalServiceError(Exception):
    """外部サービスで発生した一般的なエラー"""
    def __init__(self, message: str, service_name: str | None = None) -> None:
        self.message = message
        self.service_name = service_name
        super().__init__(self.message)


class ExternalServiceTimeoutError(ExternalServiceError):
    """外部サービスのタイムアウトエラー"""
    pass


class ExternalServiceValidationError(ExternalServiceError):
    """外部サービスのレスポンスが無効または不完全"""
    pass
```

```python
# infrastructure/gateways/google_maps_gateway_impl.py
try:
    response = requests.get(url, params=params, timeout=REQUEST_TIMEOUT_SECONDS)
except Timeout as e:
    # 技術的なエラー → ドメイン例外に変換
    raise ExternalServiceTimeoutError(
        "Request timeout: Failed to retrieve directions",
        service_name="Directions API",
    ) from e
```

#### HTTPステータスへの変換

Adapters層（API Router）でドメイン例外をHTTPステータスに変換します。

```python
# api/routes/route.py
try:
    result = usecase.execute(current_coordinate, radius)
    return RouteResponse.from_dto(result)
except RouteGenerationError as e:
    # ビジネスロジック上の失敗 → 422
    raise HTTPException(status_code=422, detail=str(e)) from e
except ExternalServiceError as e:
    # 外部サービスのエラー → 500
    raise HTTPException(status_code=500, detail=str(e)) from e
```

| ドメイン例外           | HTTPステータス            | 意味                         |
| ---------------------- | ------------------------- | ---------------------------- |
| `ValueError`           | 400 Bad Request           | リクエストパラメータが不正   |
| `RouteGenerationError` | 422 Unprocessable Entity  | 処理可能だが条件を満たせない |
| `ExternalServiceError` | 500 Internal Server Error | サーバー側の問題             |

#### 利点

- **関心の分離**: Domain層は`requests.Timeout`を知らず、`ExternalServiceTimeoutError`だけを扱う
- **一貫したエラーハンドリング**: 全層で同じ例外クラスを使用
- **デバッグ容易性**: `service_name`などのコンテキスト情報を付加できる

### 5. DTO（Data Transfer Object）

#### 概要

**DTO**は、レイヤー間でデータを受け渡すためのオブジェクトです。
各レイヤーが必要とするデータ形式が異なるため、DTOを使って変換を行います。

#### 本プロジェクトでのDTOの使い分け

```mermaid
flowchart LR
    subgraph Application
        UseCase[UseCase]
        DTO[RouteResultDto]
    end
    
    subgraph Adapters
        Router[API Router]
        Schema[RouteResponse]
    end
    
    UseCase -->|返す| DTO
    Router -->|変換| Schema
    DTO -->|from_dto| Schema
```

| 種類       | 配置場所      | 役割              | 例               |
| ---------- | ------------- | ----------------- | ---------------- |
| **DTO**    | Application層 | UseCase の出力    | `RouteResultDto` |
| **Schema** | Adapters層    | APIレスポンス形式 | `RouteResponse`  |

#### 本プロジェクトでの使用例

```python
# application/usecases/generate_route_usecase.py
class RouteResultDto(BaseModel):
    """ルート生成結果DTO（Application層の出力）"""
    
    model_config = ConfigDict(frozen=True)
    
    departure: Coordinate
    destination: Coordinate
    midpoints: list[Coordinate]
    overview_polyline: str
    midpoint_images: list[tuple[Coordinate, StreetViewImage]]
    destination_image: StreetViewImage | None = None
```

```python
# api/schemas/route.py
class RouteResponse(BaseModel):
    """APIレスポンススキーマ（Adapters層）"""
    departure: Point
    destination: MidPoint
    midpoints: list[MidPoint]
    overview_polyline: str

    @classmethod
    def from_dto(cls, dto: RouteResultDto) -> "RouteResponse":
        """DTOからAPIレスポンスに変換"""
        # Domain層のCoordinateをAPIのPoint/MidPointに変換
        # 画像データをBase64エンコード
        ...
```

#### なぜDTOとSchemaを分けるのか

| 観点 | DTO（Application層）           | Schema（Adapters層）       |
| ---- | ------------------------------ | -------------------------- |
| 依存 | Domain層の値オブジェクトを使用 | Pydantic BaseModelを継承   |
| 形式 | ビジネスロジックに最適な形式   | API仕様に最適な形式        |
| 変換 | なし                           | 画像のBase64エンコードなど |

> [!NOTE]
> **DTOの実装について**
>
> 一般的なClean Architectureでは、DTOは`@dataclass`やシンプルなデータクラスとして実装されることが多いです。
> 本プロジェクトでは、DTOを **Pydanticの`BaseModel`** として実装しています。
>
> **なぜPydanticを使うか**:
> - バリデーション機能を活用できる
> - 型安全性が向上する
> - FastAPIとの統合が容易
> - シリアライゼーションが簡単

```python
# DTOはDomain層の型を直接使用
class RouteResultDto(BaseModel):
    departure: Coordinate  # Domain層の値オブジェクト

# SchemaはAPIに最適な形式
class RouteResponse(BaseModel):
    departure: Point  # float型のlatitude/longitude
```

#### 利点

- **レイヤー間の独立性**: Application層はAPI仕様を知らない
- **変換ロジックの局所化**: `from_dto`メソッドに変換処理を集約
- **スキーマ変更の影響範囲限定**: API仕様が変わってもUseCase は影響を受けない

## 付録: 前提知識

> この章は、Clean ArchitectureやDDDに馴染みのない方向けの補足資料です。
> 本編を読んで「なぜこうなっているの？」と思った箇所の理解を助けます。

### なぜソフトウェアアーキテクチャを考えるのか

#### 🏗️ そもそもアーキテクチャとは？

**ソフトウェアアーキテクチャ**とは、システム全体の構造や設計方針のことです。
建築で言えば「設計図」に相当し、以下のようなことを決めます：

- コードをどのように分割・整理するか
- 各部分がどのように連携するか
- 変更に強い構造をどう作るか

#### 🤔 アーキテクチャなしで開発するとどうなる？

小さなスクリプトなら問題ありませんが、プロジェクトが成長すると...

```mermaid
flowchart LR
    subgraph start [開発初期]
        S1[機能A] --> S2[機能B]
        S2 --> S3[機能C]
    end
    
    subgraph growth [成長後]
        G1[機能A] <--> G2[機能B]
        G2 <--> G3[機能C]
        G3 <--> G1
        G1 <--> G4[機能D]
        G4 <--> G2
        G4 <--> G5[機能E]
        G5 <--> G3
    end
    
    start -->|時間経過| growth
```

##### よくある問題

| 問題                   | 症状                           | 原因             |
| ---------------------- | ------------------------------ | ---------------- |
| **スパゲッティコード** | どこを直せばいいか分からない   | 責務の分離がない |
| **修正の連鎖**         | 1箇所直すと別の場所が壊れる    | 依存関係が複雑   |
| **テストが書けない**   | DBや外部APIがないと動かない    | 密結合           |
| **新機能追加が遅い**   | 既存コードの理解に時間がかかる | 構造がない       |
| **技術的負債**         | 「後で直す」が永遠に来ない     | 設計指針がない   |

##### 具体例：密結合のコード

```python
# ❌ アーキテクチャなし：すべてが1ファイルに
def handle_request(request):
    # HTTPの処理
    lat = float(request.args.get("lat"))
    lng = float(request.args.get("lng"))
    
    # バリデーション
    if not (-90 <= lat <= 90):
        return {"error": "Invalid latitude"}, 400
    
    # ビジネスロジック
    destination = generate_random_point(lat, lng, radius=500)
    
    # 外部API呼び出し
    response = requests.get(f"https://maps.googleapis.com/...", params={...})
    route = response.json()
    
    # DBに保存
    conn = sqlite3.connect("app.db")
    cursor = conn.cursor()
    cursor.execute("INSERT INTO routes ...")
    
    # レスポンス生成
    return {"route": route}
```

このコードの問題：
- **テスト困難**: Google Maps API とDB がないとテストできない
- **変更困難**: DBをPostgreSQLに変えたら？別のAPIを使いたくなったら？
- **理解困難**: 何をしているのか一目で分からない

#### ✅ アーキテクチャがあると何が変わる？

```mermaid
flowchart TB
    subgraph arch [アーキテクチャあり]
        direction TB
        
        subgraph layer1 [プレゼンテーション層]
            API[API Handler]
        end
        
        subgraph layer2 [ビジネスロジック層]
            UC[UseCase]
        end
        
        subgraph layer3 [データアクセス層]
            GW[Gateway]
        end
    end
    
    API --> UC
    UC --> GW
```

| 観点             | アーキテクチャなし         | アーキテクチャあり         |
| ---------------- | -------------------------- | -------------------------- |
| コードの場所     | 「どこに書こう...」        | 「この層に書く」と明確     |
| 変更の影響       | 「どこに影響する...？」    | 「この層だけ」と限定       |
| テスト           | 実環境が必要               | モックで単体テスト可能     |
| 新メンバーの参入 | 全体を理解しないと触れない | 担当レイヤーから理解できる |

#### 📊 いつアーキテクチャを考えるべき？

| プロジェクトの特徴      | アーキテクチャの必要性 | 理由                     |
| ----------------------- | ---------------------- | ------------------------ |
| 1回使い捨てのスクリプト | 低い                   | 保守する必要がない       |
| 個人の小規模ツール      | 低〜中                 | 自分だけが触るなら柔軟に |
| チーム開発              | **高い**               | 共通の設計指針が必要     |
| 長期運用するサービス    | **高い**               | 保守性・拡張性が重要     |
| 外部APIやDBを使う       | **高い**               | 依存関係の管理が必要     |

**本プロジェクト（散歩アプリ）の場合:**
- ✅ チームで開発している
- ✅ 長期的に運用・拡張する予定
- ✅ 外部API（Google Maps）に依存
- → **しっかりアーキテクチャを考える価値がある**

#### 🎯 アーキテクチャの目的（まとめ）

```
アーキテクチャの目的は「変更を容易にすること」

要件は変わる。技術も変わる。人も変わる。
変化に対応できるソフトウェアを作るために、アーキテクチャがある。
```

次のセクションでは、そのための具体的なアプローチとして **Clean Architecture** と **DDD** を紹介します。

### Clean Architecture とは

Clean Architecture は、Robert C. Martin（通称 Uncle Bob）が提唱したソフトウェアアーキテクチャの設計原則です。
**「ビジネスロジックを技術的な詳細から守る」** ことを最大の目的としています。

#### 🤔 なぜ必要なのか？

まず、Clean Architecture がない場合の問題を見てみましょう。

##### 問題のあるコード例

```python
# ❌ Bad: フレームワークとDBに直接依存
from flask import Flask, request
import sqlite3

app = Flask(__name__)

@app.route("/route")
def get_route():
    # ビジネスロジックがHTTPフレームワーク（Flask）の中に埋め込まれている
    lat = float(request.args.get("lat"))
    lng = float(request.args.get("lng"))
    
    # ビジネスロジックがDBの実装詳細に直接依存
    conn = sqlite3.connect("routes.db")
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM routes WHERE lat = ?", (lat,))
    
    # Google Maps APIの呼び出しも直接書かれている
    response = requests.get(f"https://maps.googleapis.com/...")
    
    return {"route": response.json()}
```

このコードの問題点：

| 問題                            | 影響                         |
| ------------------------------- | ---------------------------- |
| FlaskからDjangoに変えたい       | ビジネスロジックごと書き直し |
| SQLiteからPostgreSQLに変えたい  | SQL文を全部見直し            |
| Google Maps → 別のAPIに変えたい | どこに影響があるか分からない |
| ユニットテストを書きたい        | DBやAPIがないと動かない      |

```mermaid
flowchart LR
    subgraph problem [従来の問題: すべてが密結合]
        BL[ビジネスロジック]
        DB[(Database)]
        FW[Framework]
        API[外部API]
    end
    
    BL -->|直接依存| DB
    BL -->|直接依存| FW
    BL -->|直接依存| API
```

#### 💡 Clean Architecture の解決策

**「依存の方向を内側に向ける」** というシンプルなルールでこれを解決します。

```
外側 → 内側 への依存は OK
内側 → 外側 への依存は NG
```

```mermaid
flowchart TB
    subgraph layers [Clean Architecture の同心円]
        direction TB
        
        subgraph L1 [外側: Frameworks & Drivers]
            FW[Web Framework]
            DB[(Database)]
            API[外部API]
        end
        
        subgraph L2 [Interface Adapters]
            Controller[Controller]
            Gateway[Gateway]
            Presenter[Presenter]
        end
        
        subgraph L3 [Application Business Rules]
            UseCase[Use Cases]
        end
        
        subgraph L4 [中心: Enterprise Business Rules]
            Entity[Entities]
        end
    end
    
    FW --> Controller
    DB --> Gateway
    Controller --> UseCase
    Gateway --> UseCase
    UseCase --> Entity
```

#### 📚 4つの層の役割

| 層                       | 別名           | 役割                                  | 変更頻度           |
| ------------------------ | -------------- | ------------------------------------- | ------------------ |
| **Entities**             | Domain         | ビジネスルール（緯度は-90〜90度など） | ほとんど変わらない |
| **Use Cases**            | Application    | アプリケーション固有のロジック        | たまに変わる       |
| **Interface Adapters**   | Adapters       | データ形式の変換（JSON↔オブジェクト） | 時々変わる         |
| **Frameworks & Drivers** | Infrastructure | 技術的な詳細（HTTP、DB、外部API）     | よく変わる         |

**ポイント**: 変更頻度が高いものほど外側に配置します。

#### 🔄 依存性逆転の原則（DIP）

「内側は外側を知らない」を実現する鍵が **依存性逆転の原則** です。

##### 逆転前（普通の依存）

```python
# UseCase が Gateway の具体的な実装を知っている
class GenerateRouteUseCase:
    def __init__(self):
        self.gateway = GoogleMapsGateway()  # 具体的なクラスに依存 ❌
```

##### 逆転後（インターフェースを使う）

```python
# UseCase はインターフェースだけを知っている
class GenerateRouteUseCase:
    def __init__(self, gateway: GoogleMapsGateway):  # インターフェースに依存 ✅
        self.gateway = gateway
```

```mermaid
flowchart LR
    subgraph before [逆転前]
        UC1[UseCase] -->|依存| Impl1[GoogleMapsGateway]
    end
    
    subgraph after [逆転後]
        UC2[UseCase] -->|依存| IF[GoogleMapsGateway]
        Impl2[GoogleMapsGatewayImpl] -.->|実装| IF
    end
```

**なぜ「逆転」？**
- 普通: 上位モジュール → 下位モジュール に依存
- 逆転後: どちらも **抽象（インターフェース）** に依存

#### ✅ Clean Architecture のメリット

| メリット             | 説明                                         |
| -------------------- | -------------------------------------------- |
| **テスト容易性**     | モックを注入してユニットテストが書ける       |
| **変更容易性**       | フレームワークやDBを変更しても内側は影響なし |
| **独立した開発**     | UIチームとバックエンドチームが並行開発できる |
| **技術の進化に対応** | 新技術への移行が段階的にできる               |

##### 実際の効果（本プロジェクトの場合）

```
Google Maps API → 別の地図API に変更したい場合:

変更が必要なファイル:
  ✅ infrastructure/gateways/google_maps_gateway_impl.py

変更が不要なファイル:
  ✅ application/usecases/generate_route_usecase.py
  ✅ domain/value_objects/coordinate.py
  ✅ domain/services/route_service.py
```

### DDD（ドメイン駆動設計）とは

DDD（Domain-Driven Design）は、Eric Evans が提唱したソフトウェア設計手法です。
**「ビジネスの専門家とエンジニアが同じ言葉で会話し、その言葉をそのままコードにする」** ことを目指します。

#### 🤔 なぜ必要なのか？

##### 技術者とビジネス担当者の会話（DDDなし）

```
ビジネス: 「ユーザーの現在地から半径500m以内の目的地を探して」
エンジニア: 「はい、float の lat と lng を受け取って、Math.sqrt で距離計算して...」
ビジネス: 「え、latって何？」
```

##### DDDがある場合

```
ビジネス: 「ユーザーの現在地から半径500m以内の目的地を探して」
エンジニア: 「はい、Coordinate（座標）を受け取って、generate_random_point で...」
ビジネス: 「座標と目的地生成ね、分かる！」
```

#### 📖 ユビキタス言語（Ubiquitous Language）

**チーム全員が使う共通の言葉** を定義し、コードにもその言葉を使います。

| ビジネス用語 | コード上の表現     | 説明                       |
| ------------ | ------------------ | -------------------------- |
| 座標         | `Coordinate`       | 緯度と経度のペア           |
| ルート       | Route / Directions | 出発地から目的地までの経路 |
| 中間地点     | Midpoint           | ルートの途中にある地点     |
| 目的地       | Destination        | 散歩の終点                 |

**効果**: ドキュメント、会話、コードで同じ言葉を使うため、認識のズレが減ります。

#### 🧱 DDDの主要な設計パターン

DDDには「戦略的設計」と「戦術的設計」がありますが、ここでは本プロジェクトで使っている**戦術的設計パターン**を説明します。

##### 1. 値オブジェクト（Value Object）

**「値」そのものを表すオブジェクト。同一性（ID）を持たず、値が同じなら同じものとみなす。**

```python
# 1000円札を2枚持っていて、どちらの1000円札かは気にしない
# → これが「値オブジェクト」的な考え方

class Coordinate(BaseModel):
    """座標を表す値オブジェクト"""
    
    model_config = ConfigDict(frozen=True)  # frozen=True で不変（イミュータブル）に
    
    latitude: float = Field(
        ge=-90.0,
        le=90.0,
        description="緯度の値 (-90から90の範囲)",
    )
    longitude: float = Field(
        ge=-180.0,
        le=180.0,
        description="経度の値 (-180から180の範囲)",
    )
    # Pydanticが自動的にバリデーションを行う（不正な値は作れない）
```

**値オブジェクトの特徴:**

| 特徴             | 説明                     | コード例                                                             |
| ---------------- | ------------------------ | -------------------------------------------------------------------- |
| 不変             | 一度作ったら変更できない | `model_config = ConfigDict(frozen=True)`                             |
| 自己検証         | 生成時にルールをチェック | Pydanticの`Field`によるバリデーション                                |
| 等価性は値で判断 | 同じ値なら同じ           | `Coordinate(lat=35.0, lng=139.0) == Coordinate(lat=35.0, lng=139.0)` |
| 副作用なし       | メソッドは新しい値を返す | 元のオブジェクトは変わらない                                         |

**なぜプリミティブ型（float）ではダメなのか？**

```python
# ❌ Bad: プリミティブ型
def get_distance(lat1: float, lng1: float, lat2: float, lng2: float):
    pass  # lat と lng を間違えても気づかない

# ✅ Good: 値オブジェクト
def get_distance(point1: Coordinate, point2: Coordinate):
    pass  # 型で意味が明確
```

##### 2. エンティティ（Entity）

**「同一性（ID）」を持つオブジェクト。属性が変わっても同じIDなら同じものとみなす。**

```python
# 例: 人は名前や住所が変わっても、同じ「人」
# → これが「エンティティ」的な考え方

@dataclass
class User:
    id: str  # このIDで同一性を判断
    name: str
    email: str
    
    def __eq__(self, other):
        return self.id == other.id  # 同じIDなら同じUser
```

**本プロジェクトでの補足**: 現在のプロジェクトはステートレス（状態を持たない）なAPIのため、エンティティは使っていません。DBにユーザー情報を保存する場合などに使用します。

##### 値オブジェクト vs エンティティ

| 観点           | 値オブジェクト                               | エンティティ         |
| -------------- | -------------------------------------------- | -------------------- |
| 同一性         | 値が同じなら同じ                             | IDが同じなら同じ     |
| 可変性         | 不変（Immutable）                            | 可変（Mutable）      |
| 例             | 座標、金額、日付                             | ユーザー、注文、商品 |
| 本プロジェクト | `Coordinate`, `ImageSize`, `StreetViewImage` | （現在は未使用）     |

##### 3. ドメインサービス（Domain Service）

**特定のエンティティや値オブジェクトに属さないビジネスロジック**を配置します。

```python
# 「2点間の中間地点を求める」はどの Coordinate に属するロジック？
# → どちらでもない → ドメインサービスに配置

# domain/services/route_service.py
def calculate_midpoint(route_coordinates: list[Coordinate]) -> Coordinate:
    """ルートの中間地点を計算する"""
    midpoint_index = len(route_coordinates) // 2
    return route_coordinates[midpoint_index]


def calculate_distance(point1: Coordinate, point2: Coordinate) -> float:
    """2点間の距離を計算する（Haversine公式）"""
    # ... 計算ロジック
```

**ドメインサービスに置くべきロジックの判断基準:**

| 条件                         | 配置先                     |
| ---------------------------- | -------------------------- |
| 単一のオブジェクトの操作     | そのオブジェクトのメソッド |
| 複数のオブジェクトを跨ぐ操作 | ドメインサービス           |
| オブジェクトに属すと不自然   | ドメインサービス           |

```python
# Coordinate クラスのメソッドだと不自然な例
coordinate.calculate_midpoint_with([other1, other2])  # ❌ 不自然

# ドメインサービスなら自然
route_service.calculate_midpoint([coord1, coord2, coord3])  # ✅ 自然
```

#### 🗂️ 本プロジェクトでのDDD適用

| パターン         | 配置場所                | 具体例                                         |
| ---------------- | ----------------------- | ---------------------------------------------- |
| 値オブジェクト   | `domain/value_objects/` | `Coordinate`, `ImageSize`, `StreetViewImage`   |
| ドメインサービス | `domain/services/`      | `route_service`, `coordinate_service`          |
| ドメイン例外     | `domain/exceptions/`    | `ExternalServiceError`, `RouteGenerationError` |

#### ✅ DDDのメリット

| メリット                   | 説明                                                     |
| -------------------------- | -------------------------------------------------------- |
| **コミュニケーション向上** | ビジネスと技術者が同じ言葉で会話できる                   |
| **バグの削減**             | 型安全により、緯度と経度の取り違えなどを防止             |
| **ドメイン知識の蓄積**     | ビジネスルールがコードとして残る                         |
| **変更への強さ**           | ビジネスルールがDomain層に集約されているので見つけやすい |

### Clean Architecture と DDD の関係

Clean Architecture と DDD は **補完関係** にあります。

```mermaid
flowchart TB
    subgraph ca [Clean Architecture]
        direction TB
        CA1[アーキテクチャのルール]
        CA2[依存の方向を制御]
    end
    
    subgraph ddd [DDD]
        direction TB
        DDD1[設計パターン]
        DDD2[ビジネスをコードで表現]
    end
    
    ca --> |Domain層で| ddd
```

| 観点         | Clean Architecture       | DDD                          |
| ------------ | ------------------------ | ---------------------------- |
| 焦点         | アーキテクチャ（層構造） | ドメインモデリング           |
| 解決する問題 | 技術への依存             | ビジネスとコードの乖離       |
| 主な成果物   | 層構造、依存ルール       | 値オブジェクト、エンティティ |
| 組み合わせ   | Domain層に               | DDDのパターンを適用          |

**本プロジェクトでの組み合わせ:**
- **Clean Architecture**: 4層構造で依存の方向を管理
- **DDD**: Domain層で値オブジェクトやドメインサービスを活用

### Clean Architecture と他のアーキテクチャの比較

Clean Architecture は数あるアーキテクチャの一つです。ここでは代表的なアーキテクチャと比較して、それぞれの特徴を理解しましょう。

#### 🏛️ 代表的なアーキテクチャ

##### 1. MVC（Model-View-Controller）

最も広く知られているアーキテクチャパターンです。

```mermaid
flowchart LR
    User((User)) --> Controller
    Controller --> Model
    Controller --> View
    Model --> View
    View --> User
```

| コンポーネント | 役割                                    |
| -------------- | --------------------------------------- |
| **Model**      | データとビジネスロジック                |
| **View**       | 画面表示                                |
| **Controller** | ユーザー入力の処理、ModelとViewの橋渡し |

**特徴:**
- シンプルで理解しやすい
- Web フレームワーク（Rails, Django, Laravel）で広く採用
- 大規模になると Model が肥大化しやすい（Fat Model 問題）

##### 2. レイヤードアーキテクチャ（3層/N層）

伝統的な階層構造のアーキテクチャです。

```mermaid
flowchart TB
    subgraph layers [レイヤードアーキテクチャ]
        direction TB
        PL[Presentation Layer]
        BL[Business Logic Layer]
        DL[Data Access Layer]
        DB[(Database)]
    end
    
    PL --> BL
    BL --> DL
    DL --> DB
```

| 層                 | 役割                   |
| ------------------ | ---------------------- |
| **Presentation**   | UI、API エンドポイント |
| **Business Logic** | ビジネスルール         |
| **Data Access**    | データベースアクセス   |

**特徴:**
- 層ごとの責務が明確
- 上から下への依存（上位層が下位層に依存）
- 下位層の変更が上位層に影響しやすい

##### 3. ヘキサゴナルアーキテクチャ（Ports & Adapters）

Alistair Cockburn が提唱。Clean Architecture の元になったアーキテクチャの一つです。

```mermaid
flowchart TB
    subgraph hex [ヘキサゴナルアーキテクチャ]
        subgraph core [Application Core]
            Domain[Domain]
            Ports[Ports]
        end
        
        WebAdapter[Web Adapter]
        DBAdapter[DB Adapter]
        APIAdapter[External API Adapter]
    end
    
    WebAdapter --> Ports
    DBAdapter --> Ports
    APIAdapter --> Ports
```

**特徴:**
- アプリケーションコアを中心に、外部との接続点（Port）を定義
- 外部サービスは Adapter を通じて接続
- テスト時に Adapter を差し替え可能

##### 4. オニオンアーキテクチャ

Jeffrey Palermo が提唱。ヘキサゴナルを発展させたアーキテクチャです。

```mermaid
flowchart TB
    subgraph onion [オニオンアーキテクチャ]
        direction TB
        
        subgraph outer [Infrastructure]
            UI[UI]
            DB[(Database)]
            External[External Services]
        end
        
        subgraph middle [Application Services]
            AppSvc[Application Services]
        end
        
        subgraph inner [Domain Model]
            DomainSvc[Domain Services]
            Entities[Entities]
        end
    end
    
    UI --> AppSvc
    DB --> AppSvc
    External --> AppSvc
    AppSvc --> DomainSvc
    DomainSvc --> Entities
```

**特徴:**
- 玉ねぎのように層が重なる構造
- Domain Model が中心（最も安定）
- 依存は常に内側に向かう

#### 📊 アーキテクチャ比較表

| 観点                   | MVC          | レイヤード | ヘキサゴナル | オニオン | Clean Architecture |
| ---------------------- | ------------ | ---------- | ------------ | -------- | ------------------ |
| **複雑さ**             | 低           | 低〜中     | 中           | 中〜高   | 中〜高             |
| **依存の方向**         | 特に規定なし | 上→下      | 外→内        | 外→内    | 外→内              |
| **テスト容易性**       | 中           | 中         | 高           | 高       | 高                 |
| **学習コスト**         | 低           | 低         | 中           | 中〜高   | 中〜高             |
| **適したプロジェクト** | 小〜中規模   | 中規模     | 中〜大規模   | 大規模   | 中〜大規模         |

#### 🔍 Clean Architecture の位置づけ

Clean Architecture は、ヘキサゴナルアーキテクチャとオニオンアーキテクチャのアイデアを統合・整理したものです。

```mermaid
flowchart LR
    subgraph history [アーキテクチャの系譜]
        direction LR
        Hex[ヘキサゴナル<br/>2005年]
        Onion[オニオン<br/>2008年]
        Clean[Clean Architecture<br/>2012年]
    end
    
    Hex --> Clean
    Onion --> Clean
```

| 共通点     | 説明                                   |
| ---------- | -------------------------------------- |
| 依存の方向 | すべて「外側から内側」への依存         |
| 中心の概念 | ビジネスロジック/ドメインが中心        |
| 目的       | 技術的な詳細からビジネスロジックを守る |

| 違い           | 説明                                           |
| -------------- | ---------------------------------------------- |
| 層の名前       | Clean Architecture は4つの同心円で明示的に定義 |
| 具体的なルール | Clean Architecture は依存性ルールを厳密に規定  |
| 知名度         | Clean Architecture が最も広く知られている      |

#### 🎯 アーキテクチャの選び方

```mermaid
flowchart TD
    Start[プロジェクト開始] --> Q1{規模は?}
    
    Q1 -->|小規模・短期| MVC[MVC で十分]
    Q1 -->|中規模以上| Q2{外部依存は多い?}
    
    Q2 -->|少ない| Layered[レイヤードアーキテクチャ]
    Q2 -->|多い| Q3{テスト重視?}
    
    Q3 -->|はい| Clean[Clean Architecture]
    Q3 -->|普通| Hex[ヘキサゴナル/オニオン]
```

| プロジェクトの特徴           | おすすめ                 |
| ---------------------------- | ------------------------ |
| 学習目的、プロトタイプ       | MVC                      |
| 社内ツール、小規模API        | レイヤード               |
| 外部API連携が多い、長期運用  | **Clean Architecture**   |
| ドメインが複雑、大規模チーム | Clean Architecture + DDD |

#### 💡 本プロジェクトでの選択理由

**なぜ Clean Architecture を選んだか:**

1. **外部API（Google Maps）への依存** → テスト時にモックに差し替えたい
2. **長期的な運用を想定** → 技術の変更に耐えられる構造が必要
3. **チーム開発** → 明確なルールがあると共同作業しやすい

**なぜ MVC やレイヤードではないのか:**

- MVC: Controller が肥大化しやすく、外部APIとの結合が密になりやすい
- レイヤード: 下位層（DB、外部API）の変更が上位層に影響しやすい

**結論**: 「外部依存が多く、長期運用するプロジェクト」には Clean Architecture が適している

(↑正直今回の場合はレイヤードアーキテクチャで十分です。趣味でクリーンアーキテクチャにしたので、問題があれば変えます)
