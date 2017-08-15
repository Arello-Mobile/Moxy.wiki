DetailsActivity.java:
```java
public class DetailsActivity extends MvpAppCompatActivity implements DetailsView {

	@InjectPresenter
	DetailsPresenter mDetailsPresenter;

	@ProvidePresenter
	DetailsPresenter provideDetailsPresenter() {
		return new DetailsPresenter(getIntent().getLongExtra("extraDetailsId", 0));
	}

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_details);
	}

	@Override
	public void showDetails(String details) {
		Log.i(DetailsActivity.class.getSimpleName(), details);
	}
}
```
<br />

DetailsPresenter.java:
```java
@InjectViewState
public class DetailsPresenter extends MvpPresenter<DetailsView> {
	public DetailsPresenter(long newsId) {
		loadNews(newsId);
	}

	private void loadNews(long newsId) {
		getViewState().showDetails("Details of \"" + newsId + "\"");
	}
}
```
<br />

DetailsView.java:
```java
public interface DetailsView extends MvpView {
	void showDetails(String details);
}
```