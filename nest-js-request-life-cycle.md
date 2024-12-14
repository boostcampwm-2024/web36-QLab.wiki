<p>NestJS는 미들웨어, 가드, 인터셉터, 파이프, 예외 필터를 사용하여 요청과 응답을 다양한 방식으로 처리할 수 있습니다.</p>
<p>각각의 기능은 다른 목적을 가지고 있으며, 요청이 서버에 도달하고 응답을 반환할 때까지의 과정에서 특정한 역할을 수행합니다.</p>

<img src="https://github.com/user-attachments/assets/db9d3780-ad9b-48af-b54f-3c93ad038af6" width=700>

구성요소 | 역할 | 용도 | 실행순서
-- | -- | -- | --
Middleware | 요청을 가로채고 사전 처리 | 로깅,인증 | 요청이 들어오자마자
Guard | 요청의 접근 허용 여부 판단 | 인증, 권한 부여 | 미들웨어 다음
Interceptor | 요청/응답을 가로채고 변형 | 응답 변형,캐싱,로깅 | 가드 이후,컨트롤러 전후
Pipe | 데이터 변형 및 유효성 검사 | 유효성 검사,데이터 변환 | 인터셉터 다음
Exception Filter | 예외 대한 응답 처리 | 예외 대한 응답 처리 | 응답 인터셉터 후


<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/901251a3-9810-4034-9af3-e852bc418050/862eeae7-b621-4526-aff3-7c376d59e228/image.png" alt="image.png"></p>
<h2><strong>Middleware (미들웨어)</strong></h2>
<p><strong>용도</strong></p>
<ul>
<li>인증, 로깅, 요청의 변형 및 기타 사전 처리가 필요한 작업에 사용됩니다.</li>
</ul>
<p><strong>실행 순서</strong></p>
<ul>
<li>요청시 가장 먼저 호출됩니다.</li>
</ul>
<p><strong>특징</strong></p>
<ul>
<li>모듈단위로 등록할 수 있습니다.</li>
</ul>
<p><strong>예시</strong></p>
<ul>
<li>요청의 헤더나 본문을 확인</li>
<li>특정 경로에 대한 접근 권한을 사전 처리하는 경우.</li>
</ul>
<pre><code class="language-jsx">@Injectable()
export class LoggerMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: Function) {
    console.log('Request...', req.method, req.path);
    next();
  }
}

@Module({
  imports: [CatsModule],
})
export class AppModule implements NestModule {
  configure(consumer: MiddlewareConsumer) {
    consumer
      .apply(LoggerMiddleware)
      .forRoutes('cats');
  }
}
</code></pre>
<h3><strong>Middleware에서 next()를 호출하는 이유</strong></h3>
<p>Middleware는 요청을 처리한 뒤, 다음 미들웨어나 라우트 핸들러로 요청을 넘기기 위해 next() 메서드를 명시적으로 호출해야 합니다. 이는 Express/Fastify 기반 프레임워크의 미들웨어 체인 구조에서 비롯된 설계입니다.</p>
<p>반면, Guard, Pipe, Interceptor와 같은 NestJS 컴포넌트는 요청 흐름이 자동으로 제어되기 때문에 next()를 호출하지 않아도 다음 단계로 요청이 넘어갑니다. 이는 NestJS가 이러한 컴포넌트를 추상화하여 NestJS 내부 흐름 체인에서 자동으로 처리하기 때문입니다.</p>
<h3><strong>그렇다면, 왜 Middleware는 완전히 추상화하지 않았을까?</strong></h3>
<p>NestJS는 Express 또는 Fastify와 같은 미들웨어 기반 프레임워크 위에서 동작합니다. 이들 프레임워크는 요청-응답 처리의 핵심 설계로 미들웨어 체인 방식을 사용하며, NestJS도 이러한 본질을 유지했습니다.</p>
<p>미들웨어를 완전히 추상화하지 않은 이유는 다음과 같습니다:</p>
<p><strong>Express/Fastify 생태계와의 호환성</strong></p>
<p>미들웨어를 완전히 추상화했다면, 기존의 Express/Fastify 미들웨어(예: cors, helmet, cookie-parser)를 NestJS에서 사용하는 데 어려움이 생겼을 것입니다.</p>
<p><strong>유연성 유지</strong></p>
<p>미들웨어는 요청의 초기 단계에서 가장 자유롭게 요청과 응답 객체를 조작할 수 있습니다. 이를 제한하거나 추상화하면 미들웨어 본연의 유연성이 떨어질 수 있습니다.</p>
<p>결론적으로, NestJS는 미들웨어의 유연성을 유지하면서 Express/Fastify 생태계와의 호환성을 극대화하기 위해 미들웨어를 완전히 추상화하지 않았습니다. Guard, Pipe, Interceptor는 NestJS가 제공하는 고수준 추상화된 컴포넌트로, 미들웨어와는 역할과 목적이 다릅니다.</p>
<h2><strong>Guard (가드)</strong></h2>
<p><strong>용도</strong></p>
<ul>
<li>요청이 처리될 수 있는지 결정하는 작업에 사용</li>
<li>인증이 필요하거나 특정 역할을 요구하는 경우</li>
</ul>
<p><strong>실행 순서</strong></p>
<ul>
<li>미들웨어 다음에 실행되며, 라우트 핸들러가 호출되기 전 요청을 필터링합니다.</li>
</ul>
<p><strong>특징</strong></p>
<ul>
<li>boolean으로 반환하여 허용,거부를 결정할 수 있습니다**.**</li>
<li>ExecutionContext(http외 프로토콜,데코레이터,현재 메서드 or 객체)를 알 수 있습니다.</li>
</ul>
<p><strong>예시</strong></p>
<ul>
<li>JWT 토큰을 확인하여 요청을 허용하거나 특정 사용자의 역할에 따라 라우트에 접근을 허용하는 경우.</li>
</ul>
<pre><code class="language-tsx">@Injectable()
export class RoleGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean | Promise&lt;boolean&gt; | Observable&lt;boolean&gt; {
    const request = context.switchToHttp().getRequest();
    return validateRequest(request);}
}

@Controller('cats')
@UseGuards(RolesGuard)
export class CatsController {
	@UseGuards(RolesGuard)  
	findAdminCats() {
    return 'This action returns cats for admin users only';
  }
}
</code></pre>
<p>Guard는 ExecutionContext라는 객체를 인자값으로 받게됩니다.</p>
<h3>ExecutionContext</h3>
<p>NestJS에서 ExecutionContext는 요청/응답 흐름과 관련된 실행 정보를 제공하는 인터페이스이며 현재 실행 중인 요청의 컨텍스트 정보를 제공합니다.</p>
<p>이를 통해 요청의 종류(HTTP, WebSocket 등)에 따라 요청 데이터를 처리하거나, 특정 조건에 따라 로직을 분기할 수 있습니다.</p>
<h2><strong>Interceptor (인터셉터)</strong></h2>
<p><strong>용도</strong></p>
<ul>
<li>응답에 데이터를 추가하거나, 로깅, 캐싱, 타이밍과 같은 기능을 추가할 때 사용됩니다.</li>
</ul>
<p><strong>실행 순서</strong></p>
<ul>
<li>가드 이후, 라우트 핸들러 바로 <strong>전후</strong>에 실행됩니다. 따라서 요청이 들어오기 전, 응답이 반환되기 전후에 작업을 수행할 수 있습니다.</li>
</ul>
<p><strong>특징</strong></p>
<ul>
<li>AOP와 같이 활용할 수 있습니다.</li>
</ul>
<p><strong>예시</strong></p>
<ul>
<li>데이터 포맷 변경</li>
<li>응답에 특정 값을 추가하거나 실행 시간 측정.</li>
</ul>
<pre><code class="language-tsx">@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable&lt;any&gt; {
    console.log('Before...');

    const now = Date.now();
    return next
      .handle()
      .pipe(
        tap(() =&gt; console.log(`After... ${Date.now() - now}ms`)),
      );
  }
}

@UseInterceptors(LoggingInterceptor)
export class CatsController {}
</code></pre>
<h3><strong>Observable in Interceptor</strong></h3>
<p>NestJS의 Interceptor는 RxJS Observable 객체를 반환하며, 이를 통해 컨트롤러의 반환값을 가로채고 추가 작업을 수행할 수 있습니다.</p>
<p>Interceptor는 컨트롤러의 반환값을 Observable 데이터 스트림으로 감싸 여러 RxJS 연산자를 사용하여 데이터를 변환하거나 에러를 처리하고, 비동기 작업을 수행할 수 있게 합니다.</p>
<p>주로 사용되는 연산자는 다음과 같습니다.</p>
<p><strong>map</strong></p>
<ul>
<li>****컨트롤러의 반환값(Observable 데이터)을 변환하거나, 특정 구조로 포맷팅할 때 사용됩니다.</li>
</ul>
<p><strong>tap</strong></p>
<ul>
<li>데이터 흐름 중간에 로깅, 타이밍 측정, 이벤트 트리거 등 추가 작업을 수행할 때 사용됩니다**.**</li>
<li>반환 데이터를 변경하지는 않습니다.</li>
</ul>
<p><strong>catchError</strong></p>
<ul>
<li>컨트롤러에서 발생한 에러를 포착하고, 이를 변환하거나 새로운 에러 메시지를 반환합니다.</li>
</ul>
<h2><strong>Pipe (파이프)</strong></h2>
<p><strong>용도</strong></p>
<ul>
<li>데이터가 예상한 형식과 일치하는지 확인하고, 필요에 따라 변형 작업을 수행할 때 사용됩니다.</li>
</ul>
<p><strong>실행 순서</strong></p>
<ul>
<li>가드와 인터셉터 이후에 실행되며, 라우트 핸들러가 호출되기 직전에 파이프가 실행됩니다.</li>
</ul>
<p><strong>예시</strong></p>
<ul>
<li>요청 데이터의 유효성 검사</li>
<li>데이터 변환</li>
<li>DTO(데이터 전송 객체) 적용.</li>
</ul>
<pre><code class="language-jsx">@Injectable()
export class ValidationPipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata) {
    if (typeof value !== 'string') throw new BadRequestException('Validation failed');
    return value;
  }
}
</code></pre>
<h2><strong>Exception Filter (예외 필터)</strong></h2>
<p><strong>용도</strong></p>
<ul>
<li>예외가 발생했을때에 대한 응답 처리를 할 때 사용됩니다.</li>
</ul>
<p><strong>실행 순서</strong></p>
<ul>
<li>응답에 대한 인터셉터 이후에 실행됩니다.</li>
</ul>
<p><strong>예시</strong></p>
<ul>
<li>500에러 발생시 response body 포맷팅</li>
</ul>
<pre><code class="language-tsx">@Catch()
export class ExceptionHandler implements ExceptionFilter {
  catch(error: any, host: ArgumentsHost) {
    const { getResponse } = host.switchToHttp();
    const response = getResponse();
    const status = error instanceof HttpException ? error.getStatus() : 500;
    const message = error.response?.message || error.message || 'Internal Server Error';
    response.status(status).json({
      status: false,
      error: { code: status, message },
    });
  }
}
</code></pre>
<p><strong>레퍼런스</strong></p>
<p><a href="https://docs.nestjs.com/faq/request-lifecycle">https://docs.nestjs.com/faq/request-lifecycle</a></p>
<!-- notionvc: 6c2dac06-bb4a-414c-8664-c8dfb5fd4ace -->